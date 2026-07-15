## 1. 概述

### 1.1 简介

Prefix Cache 测评能力是 AISBench 面向大模型推理服务性能评测新增的一类专项评测能力，主要用于评估推理后端在长上下文、多轮对话、长文档问答、固定 system prompt、Agent 多轮轨迹等场景下，对重复前缀 KV Cache 的复用效率。

现阶段 AISBench 已具备基础性能压测能力，并支持通过 synthetic tokenid 数据集的 `PrefixLen` 参数构造所有请求共享相同 token 前缀的测试场景。但该能力主要覆盖“随机 token 单公共前缀”场景，尚未完整覆盖 vLLM benchmark 中常见的真实文本公共前缀、多公共前缀、prefix repetition、命中率采集、DP 域聚合、PD 分离指标采集等能力。

本方案目标是在 AISBench 中补齐 Prefix Cache 标准测评能力，并将测试人员基于 AISBench 封装的 `aisbench_auto_tools_prefix` 作为上层应用集成进 AISBench，形成“底座标准能力 + 上层易用工具”的分层架构。

整体定位如下：

```text
AISBench Prefix Cache 测评能力 =
  Workload 生成能力
+ 压测执行能力
+ 服务端 Metrics 采集能力
+ 多 DP / 多实例 / PD 分离聚合能力
+ 命中率与性能收益分析能力
+ 标准化结果输出能力
```

该能力不只是判断 prefix cache 是否开启，而是要回答以下问题：

```text
1. 理论上应该命中多少？
2. 实际服务端命中了多少？
3. 哪些 DP 域 / 节点命中率异常？
4. 命中后 TTFT、Prefill Throughput、端到端吞吐是否提升？
5. 理论命中率与实际命中率的差距来自哪里？
```

### 1.2 动机

随着大模型服务进入长上下文和高复用阶段，推理性能瓶颈从单纯的 decode 吞吐逐步前移到 prefill 阶段。典型场景包括：

```text
1. 长文档问答：同一个文档被多次查询；
2. 多轮对话：历史上下文在后续请求中反复出现；
3. Agent 任务：system prompt、工具描述、任务背景反复复用；
4. 企业知识库问答：检索到的长上下文在同一会话中重复使用；
5. 固定业务模板：不同用户请求共享相同 system prompt 或 instruction。
```

Prefix Cache 的价值在于复用相同前缀对应的 KV Cache，避免重复计算 prefill。理论上，只要多个请求的 token 前缀完全一致，后续请求即可复用已有 KV Cache，从而降低 TTFT、提升 Prefill Throughput，并降低算力浪费。

但在真实工程部署中，理论可命中并不等于实际可命中。实际命中率会受到以下因素影响：

```text
1. Prefix Cache 是否真正开启；
2. 前缀 token 是否完全一致；
3. KV Cache block 粒度是否对齐；
4. Cache 容量是否足够；
5. 是否发生 eviction；
6. 请求是否被打散到不同 DP 域；
7. 多实例路由是否 cache-aware；
8. PD 分离场景下是否采集了正确的 P 节点指标；
9. 外部 KV Cache / MemCache 是否命中；
10. 服务端 metrics 是否采集完整。
```

因此，仅通过手动推算理论命中率无法判断系统真实行为。AISBench 需要提供标准化 Prefix Cache 测评能力，把“理论可命中比例、实际命中率、性能收益、异常归因”打通，提升对推理服务缓存效率的可观测和可解释能力。

### 1.3 目标

本项目目标是在 AISBench 中补齐与 vLLM benchmark 对齐的 Prefix Cache 测评能力，并形成可扩展、可复现、可集成的标准架构。

#### 1.3.1 功能目标

```text
1. 支持随机 token 公共前缀测试； 
2. 支持从真实数据集中抽取固定长度文本作为公共前缀；
3. 支持多个公共前缀，即 num_prefix / prefix_num 场景；

前缀长度可以指定，多前缀（同一个），
可以支持变长（模拟的长度和数据分布是能匹配的上的）


4. 支持 repeat_rate、prefix_len、suffix_len、output_len、request_count、seed 等参数；
5. 支持请求顺序 shuffle、group、interleave 等发送策略；
6. 支持 cold run、warmup run、hot run、compare run 分阶段执行；
7. 支持服务端 /metrics 采集 prefix cache hits / queries；
8. 支持多 DP 域分别计算命中率并按查询量加权聚合；
9. 支持多实例、PD 分离、外部 KV Cache / MemCache 场景下的指标采集；
10. 支持标准 JSON / CSV / Markdown 报告输出；
11. 支持测试小工具作为 AISBench 上层应用集成。
```

#### 1.3.2 指标目标

测评结果至少应输出以下指标：

```text
1. theoretical_hit_rate：理论命中率；
2. measured_hit_rate：实际命中率；
3. hit_rate_gap：理论与实际差距；
4. prefix_cache_queries_delta：本轮 prefix cache 查询增量；
5. prefix_cache_hits_delta：本轮 prefix cache 命中增量；
6. external_prefix_cache_hit_rate：外部 KV Cache 命中率；
7. per_dp_hit_rate：各 DP 域命中率；
8. global_hit_rate：全局加权命中率；
9. TTFT improvement：热缓存相对冷缓存 TTFT 收益；
10. Prefill throughput improvement：Prefill 吞吐收益；
11. KV cache usage：KV Cache 使用率；
12. abnormal_dp_domains：异常 DP 域列表。
```

#### 1.3.3 非目标

本次建设暂不解决以下问题：

```text
1. 不负责实现推理后端自身的 prefix cache；
2. 不负责修改 vLLM / MindIE / SGLang 的 cache 机制；
3. 不强依赖 Prometheus / Grafana 部署，优先支持直接 HTTP 拉取 /metrics；
4. 不保证在无路由控制能力时精准将请求打到指定 DP 域；
5. 不直接实现 cache-aware router，仅提供评测与诊断能力。
```

------

## 2. 用例分析

### 2.1 用例一：随机公共前缀基础验收

#### 场景描述

用户希望验证被测推理服务是否正确开启 Prefix Cache，并观察公共前缀命中后 TTFT 是否下降。

#### 输入

```text
request_count = 1000
prefix_len = 1024
suffix_len = 256
output_len = 128
num_prefixes = 1
mode = random_prefix
```

#### 测试行为

```text
1. AISBench 生成 1000 条请求；
2. 所有请求共享同一个随机 token prefix；
3. 每条请求拼接不同随机 suffix；
4. 第一轮作为 cold run；
5. 第二轮作为 hot run；
6. 对比 cold/hot 的 TTFT 和服务端 prefix cache hit rate。
```

#### 预期结果

```text
1. 第一条或第一批请求负责填充 cache；
2. 后续请求 prefix cache 命中率明显升高；
3. hot run 的 TTFT 明显低于 cold run；
4. measured_hit_rate 与 theoretical_hit_rate 接近。
```

### 2.2 用例二：真实文本公共前缀业务模拟

#### 场景描述

用户希望模拟长文档问答场景：多条请求共享同一篇长文档前缀，但每条请求的问题不同。

#### 输入

```text
mode = text_prefix
source_dataset = gsm8k/sharegpt/custom
prefix_len = 4096
suffix_len = 256
output_len = 128
request_count = 500
```

#### 测试行为

```text
1. 从数据集中抽取文本作为公共 prefix；
2. 按 tokenizer 控制 prefix token 长度；
3. 从数据集中随机抽取或生成 suffix；
4. 拼接成完整请求；
5. 执行 warmup + hot run；
6. 采集实际命中率与性能收益。
```

#### 预期结果

```text
1. 真实文本 prefix 能够被服务端复用；
2. 长 prefix 场景下 TTFT 收益明显；
3. 如果命中率偏低，需要检查 chat template、tokenizer、路由和 cache eviction。
```

### 2.3 用例三：多公共前缀 prefix repetition

#### 场景描述

用户希望模拟多个会话、多个文档或多个 system prompt 并存的服务场景。

#### 输入

```text
mode = prefix_repetition
request_count = 600
num_prefixes = 3
prefix_len = 2048
suffix_len = 512
output_len = 128
shuffle = true
```

#### 测试行为

```text
1. 生成 3 个公共 prefix；
2. 每个 prefix 对应 200 条请求；
3. 每条请求 suffix 不同；
4. 可选择按组发送或打散发送；
5. 分别统计每个 prefix 的理论复用比例；
6. 采集全局和 DP 级命中率。
```

#### 预期结果

```text
1. 每个 prefix 对应请求都能形成 cache 复用；
2. shuffle 不应显著破坏命中率；
3. 多 DP 场景下，不同 DP 域命中率应相对均衡。
```

### 2.4 用例四：多 DP 域命中率采集与聚合

#### 场景描述

用户部署了多个 DP 域，每个 DP 域有独立的 KV Cache。用户希望观察每个 DP 域的 prefix cache 命中率，并计算全局命中率。

#### 输入

```text
dp_domains:
  - dp0: 10.0.0.1:8000
  - dp1: 10.0.0.2:8000
  - dp2: 10.0.0.3:8000
```

#### 测试行为

```text
1. 测试前采集每个 DP 域 metrics_before；
2. 执行 warmup；
3. 检查每个 DP 域是否有 prefix cache queries 增量；
4. 执行 hot run；
5. 测试后采集 metrics_after；
6. 每个 DP 域单独计算 hit_rate；
7. 按 queries_delta 加权聚合 global_hit_rate。
```

#### 预期结果

```text
1. 输出每个 DP 域的 queries_delta、hits_delta、hit_rate；
2. 输出 global_hit_rate；
3. 标记低命中率或无流量的 DP 域；
4. 输出可能原因，如未预热、路由不均、metrics 配置错误等。
```

### 2.5 用例五：PD 分离场景命中率采集

#### 场景描述

用户使用 Prefill / Decode 分离架构，Prefix Cache 命中主要发生在 Prefill 节点侧。用户希望单独采集 P 节点指标。

#### 输入

```text
topology:
  mode = pd_disaggregation
  prefill_nodes:
    - p0: 10.0.0.1:8000
    - p1: 10.0.0.2:8000
  decode_nodes:
    - d0: 10.0.0.3:8000
    - d1: 10.0.0.4:8000
```

#### 测试行为

```text
1. 只对 P 节点采集 prefix cache metrics；
2. 对 D 节点采集 decode 相关性能指标；
3. 分别输出 P 侧 cache 命中率与整体请求性能；
4. 将 P 侧命中率与 TTFT 关联分析。
```

#### 预期结果

```text
1. P 节点 prefix cache hit rate 正常；
2. D 节点不被误判为 prefix cache 低命中；
3. 报告中明确区分 P/D 节点指标。
```

------

## 3. 方案设计

### 3.1 总体方案

#### 3.1.1 总体架构

AISBench Prefix Cache 测评采用分层架构：

<img width="1448" height="1086" alt="PrefixCache分层架构" src="https://github.com/user-attachments/assets/42396ff1-d191-400d-b6d8-7386d65e553f" />


#### 3.1.2 核心模块

```text
1. PrefixWorkloadGenerator
   负责生成 prefix cache 测试请求。

2. PrefixWarmupRunner
   负责执行 prefix 预热阶段。

3. PerfBenchmarkRunner
   复用 AISBench 现有性能压测执行能力。

4. MetricsCollector
   负责采集 vLLM / backend /metrics。

5. TopologyManager
   负责管理多实例、DP 域、PD 分离拓扑。

6. HitRateAnalyzer
   负责计算理论命中率、实际命中率、DP 级命中率、全局聚合命中率。

7. PerformanceAnalyzer
   负责分析 TTFT、TPOT、Prefill Throughput、吞吐收益。

8. DiagnosisEngine(未来扩展方向)
   负责输出低命中率归因建议。

9. ResultExporter
   负责输出 JSON、CSV、Markdown 报告。
```

#### 3.1.3 数据流

```text
用户配置
  │
  ▼
Prefix Cache Config Parser
  │
  ▼
Workload Generator
  │
  ├─ 生成 cold workload
  ├─ 生成 warmup workload
  └─ 生成 hot workload
  │
  ▼
Metrics Collector 采集 before metrics
  │
  ▼
Benchmark Runner 执行 warmup / hot run
  │
  ▼
Metrics Collector 采集 after metrics
  │
  ▼
HitRate Analyzer 计算命中率
  │
  ▼
Performance Analyzer 计算性能收益
  │
  ▼
Diagnosis Engine 生成归因（未来扩展，本次不做）
  │
  ▼
Result Exporter 输出结果
```

#### 3.1.4 与测试小工具的关系

测试小工具作为 AISBench 上层应用集成，不再重复实现底层能力，而是调用 AISBench 标准接口。

```text
测试小工具负责：
1. 提供更易用的 CLI；
2. 内置常用场景模板；
3. 适配内部部署环境；
4. 批量生成测试配置；
5. 输出团队熟悉的报告格式。

AISBench 底座负责：
1. 标准 workload 生成；
2. 标准 benchmark runner；
3. 标准 metrics collector；
4. 标准 hit rate analyzer；
5. 标准 result schema；
6. 标准 DFX 与异常处理。
```

------

### 3.2 技术选型

#### 3.2.1 语言与框架

| 模块       | 技术选型                       | 说明                             |
| ---------- | ------------------------------ | -------------------------------- |
| 核心实现   | Python                         | 与 AISBench 现有技术栈一致       |
| 配置管理   | Python config / YAML / JSON    | 兼容现有 AISBench 配置风格       |
| HTTP 请求  | requests / aiohttp             | 用于推理请求与 metrics 拉取      |
| 并发压测   | 复用 AISBench perf runner      | 避免重复实现压测能力             |
| 数据生成   | Python generator               | 支持随机 token、文本截取、多前缀 |
| Tokenizer  | transformers AutoTokenizer     | 保证 token 长度控制              |
| 结果输出   | JSON / CSV / Markdown          | 便于自动化和人工阅读             |
| 指标采集   | Prometheus text parser         | 直接解析 /metrics                |
| 可视化扩展 | Markdown / HTML / Grafana 可选 | 不强依赖可视化平台               |

#### 3.2.2 后端适配

本次建设优先支持 vLLM / vLLM-Ascend，后续扩展到 MindIE / SGLang。

```text
BackendMetricsAdapter:
  - VllmMetricsAdapter
  - VllmAscendMetricsAdapter
  - MindIEMetricsAdapter
  - SGLangMetricsAdapter
```

不同后端通过 adapter 屏蔽指标命名差异。

#### 3.2.3 指标口径

Prefix Cache 命中率采用 before / after 差分口径：

```text
queries_delta = queries_after - queries_before
hits_delta    = hits_after - hits_before

hit_rate = hits_delta / queries_delta
```

多 DP 全局命中率采用查询量加权聚合：

```text
global_hit_rate =
  sum(hits_delta for all dp domains)
  /
  sum(queries_delta for all dp domains)
```

不采用简单平均：

```text
错误方式：
global_hit_rate = avg(dp_hit_rate)
```

原因是不同 DP 域承载的请求量不同，必须按 queries_delta 加权。

------

### 3.3 功能与性能设计

#### 3.3.1 Workload 生成能力

新增 Prefix Cache 专用 workload 类型：

```text
synthetic_prefix_cache
```

支持三种核心模式：

| 模式              | 说明                | 对齐场景               |
| ----------------- | ------------------- | ---------------------- |
| random_prefix     | 随机 token 公共前缀 | vLLM random prefix     |
| text_prefix       | 真实文本公共前缀    | 长文档 QA / 多轮对话   |
| prefix_repetition | 多公共前缀          | vLLM prefix repetition |

##### 参数设计

```python
prefix_cache_config = {
    "mode": "random_prefix",
    "request_count": 1000,
    "prefix_len": 1024,
    "suffix_len": 256,
    "output_len": 128,
    "num_prefixes": 1,
    "repeat_rate": 1.0,
    "repeat_mode": "group",
    "shuffle": False,
    "seed": 42,
    "source_dataset": None,
    "dataset_path": None,
    "tokenizer_path": "/path/to/tokenizer",
    "separator_mode": "random_tokens",
    "save_generated_dataset": True
}
```

##### random_prefix 生成逻辑

```text
1. 使用 seed 生成固定公共 prefix token；
2. 根据 num_prefixes 生成多个 prefix；
3. 为每条请求生成随机 suffix；
4. 拼接 prompt；
5. 保存 prefix_id、prompt_id、token_len、expected_hit_tokens。
```

##### text_prefix 生成逻辑

```text
1. 加载 source_dataset；
2. 使用 tokenizer 将文本转换为 token；
3. 截取固定 prefix_len；
4. 从数据集中随机抽取 suffix；
5. 控制 suffix_len；
6. 拼接为完整 prompt。
```

##### prefix_repetition 生成逻辑

```text
request_count = 6
num_prefixes = 2

prefix_0 -> request_0, request_1, request_2
prefix_1 -> request_3, request_4, request_5
```

支持发送顺序：

```text
group：同 prefix 请求连续发送
interleave：不同 prefix 交错发送
shuffle：随机打散
```

#### 3.3.2 分阶段执行能力

Prefix Cache 测评应支持以下阶段：

| 阶段        | 说明                                              |
| ----------- | ------------------------------------------------- |
| cold_run    | 冷缓存基线测试                                    |
| warmup_run  | 前缀预热                                          |
| hot_run     | 热缓存正式压测                                    |
| compare_run | 与关闭 prefix cache 或无共享 prefix workload 对比 |

默认执行流程：

```text
metrics_before
  -> warmup_run
  -> metrics_after_warmup
  -> hot_run
  -> metrics_after_hot
  -> analysis
```

如果用户需要冷/热对比，则执行：

```text
cold_run
  -> clear cache / restart backend / use new prefix
  -> warmup_run
  -> hot_run
  -> compare
```

#### 3.3.3 Metrics 采集能力

MetricsCollector 负责从服务端 `/metrics` 拉取 Prometheus 文本格式指标。

##### 采集指标

```text
vllm:prefix_cache_queries
vllm:prefix_cache_hits
vllm:kv_cache_usage_perc
vllm:time_to_first_token_seconds
vllm:request_prefill_time_seconds
vllm:prompt_tokens_total
vllm:generation_tokens_total
```

外部 KV Cache / MemCache 场景补充：

```text
external_prefix_cache_queries
external_prefix_cache_hits
external_prefix_cache_hit_rate
```

##### 采集时机

```text
1. before_warmup
2. after_warmup
3. before_hot_run
4. after_hot_run
```

##### 差分计算

```python
def calc_hit_rate(before, after):
    q_delta = after["prefix_cache_queries"] - before["prefix_cache_queries"]
    h_delta = after["prefix_cache_hits"] - before["prefix_cache_hits"]

    if q_delta <= 0:
        return {
            "queries_delta": q_delta,
            "hits_delta": h_delta,
            "hit_rate": None,
            "status": "no_queries"
        }

    return {
        "queries_delta": q_delta,
        "hits_delta": h_delta,
        "hit_rate": h_delta / q_delta,
        "status": "ok"
    }
```

#### 3.3.4 多 DP 域采集与聚合

多 DP 域下，每个 DP 域通常拥有独立的 KV Cache / Prefix Cache，因此需要分别采集各 DP 域的 metrics，分别计算命中率，再进行全局加权聚合。

##### DP 域配置

```python
topology_config = {
    "mode": "multi_dp",
    "dp_domains": [
        {
            "dp_id": "dp0",
            "endpoint": "10.0.0.1:8000",
            "metrics_endpoint": "http://10.0.0.1:8000/metrics"
        },
        {
            "dp_id": "dp1",
            "endpoint": "10.0.0.2:8000",
            "metrics_endpoint": "http://10.0.0.2:8000/metrics"
        }
    ]
}
```

##### 单 DP 域命中率

```text
dp_hit_rate =
  (dp_hits_after - dp_hits_before)
  /
  (dp_queries_after - dp_queries_before)
```

##### 全局聚合命中率

```text
global_hit_rate =
  sum(dp_hits_delta)
  /
  sum(dp_queries_delta)
```

##### 异常判断

```text
1. queries_delta = 0：该 DP 域没有参与测试，或 metrics 采集配置错误；
2. hit_rate 明显低于均值：可能存在未预热、路由异常、cache 被驱逐等问题；
3. kv_cache_usage_perc 接近 1：可能发生 cache eviction；
4. 部分 DP 域无 metrics：可能 endpoint 配置错误；
5. warmup 后某 DP 域 queries_delta = 0：说明 warmup 未覆盖该 DP 域。
```

#### 3.3.5 PD 分离采集设计

PD 分离场景下需要区分 Prefill 节点与 Decode 节点。

```python
topology_config = {
    "mode": "pd_disaggregation",
    "prefill_nodes": [
        {
            "node_id": "p0",
            "metrics_endpoint": "http://10.0.0.1:8000/metrics"
        }
    ],
    "decode_nodes": [
        {
            "node_id": "d0",
            "metrics_endpoint": "http://10.0.0.2:8000/metrics"
        }
    ]
}
```

采集原则：

```text
1. Prefix Cache 命中率优先以 P 节点为准；
2. D 节点指标用于辅助分析 decode 性能；
3. 报告中分开展示 P 节点和 D 节点；
4. 不将 D 节点缺失 prefix cache metrics 误判为异常。
```

#### 3.3.6 性能收益分析

Prefix Cache 命中率必须和性能指标联动分析。

##### 关键性能指标

```text
1. TTFT
2. TPOT
3. E2E latency
4. Prefill throughput
5. Request throughput
6. Output token throughput
7. KV cache usage
```

##### 收益计算

```text
ttft_improvement =
  (cold_ttft_p50 - hot_ttft_p50) / cold_ttft_p50

prefill_throughput_improvement =
  (hot_prefill_throughput - cold_prefill_throughput)
  /
  cold_prefill_throughput
```

##### 关联分析

报告中应展示：

```text
1. hit_rate 与 TTFT 的关系；
2. hit_rate 与 prefill throughput 的关系；
3. KV cache usage 与 hit_rate 的关系；
4. per_dp_hit_rate 与 per_dp TTFT 的关系；
5. measured_hit_rate 与 theoretical_hit_rate 的差距。
```

#### 3.3.7 结果输出

##### JSON 结果格式

```json
{
  "prefix_cache": {
    "config": {
      "mode": "prefix_repetition",
      "request_count": 600,
      "prefix_len": 2048,
      "suffix_len": 512,
      "num_prefixes": 3,
      "shuffle": true,
      "seed": 42
    },
    "global": {
      "theoretical_hit_rate": 0.95,
      "measured_hit_rate": 0.87,
      "hit_rate_gap": 0.08,
      "queries_delta": 100000,
      "hits_delta": 87000,
      "external_hit_rate": 0.65
    },
    "performance": {
      "cold_ttft_p50_ms": 1200,
      "hot_ttft_p50_ms": 700,
      "ttft_improvement": 0.416,
      "prefill_throughput_improvement": 0.35
    },
    "dp_domains": [
      {
        "dp_id": "dp0",
        "queries_delta": 50000,
        "hits_delta": 46000,
        "hit_rate": 0.92,
        "status": "ok"
      },
      {
        "dp_id": "dp1",
        "queries_delta": 50000,
        "hits_delta": 41000,
        "hit_rate": 0.82,
        "status": "low_hit_rate"
      }
    ],
    "diagnosis": [
      "dp1 hit rate is lower than dp0",
      "possible warmup coverage or routing imbalance"
    ]
  }
}
```

##### CSV 输出字段

```text
run_id
mode
request_count
prefix_len
suffix_len
num_prefixes
theoretical_hit_rate
measured_hit_rate
hit_rate_gap
global_queries_delta
global_hits_delta
ttft_p50_cold
ttft_p50_hot
ttft_improvement
prefill_throughput_improvement
abnormal_dp_count
```

##### Markdown 报告

报告包含：

```text
1. 测试配置；
2. Workload 摘要；
3. 全局命中率；
4. DP 域命中率明细；
5. cold/hot 性能对比；
6. 异常诊断；
7. 调优建议。
```

------

### 3.4 安全隐私与 DFX 设计

#### 3.4.1 安全设计

##### 数据安全

```text
1. 默认不保存完整 prompt，仅保存 hash、长度、prefix_id；
2. 用户可配置 save_prompt = true 保存明文；
3. 对真实业务数据集生成的 workload，应支持脱敏字段；
4. 报告中默认不展示原始请求内容；
5. 支持输出数据目录权限控制。
```

##### 访问安全

```text
1. metrics endpoint 支持配置 token / header；
2. 内网部署场景下支持 HTTP；
3. 跨网段访问需由用户显式配置；
4. 不自动扫描未知网段；
5. 不采集与测试无关的服务信息。
```

##### 多租户隔离

```text
1. 不跨租户复用测试数据；
2. 结果目录按 run_id 隔离；
3. 支持 cache salt 信息记录，但不输出敏感 salt 值；
4. 多用户运行时避免结果文件覆盖。
```

#### 3.4.2 隐私设计

```text
1. 对真实文本 prefix，可只保存 token 长度和 hash；
2. 对 suffix，可只保存长度分布；
3. 对异常样本，可只保存 request_id；
4. 支持用户开启 debug 后再保存原文；
5. 报告中避免打印完整 prompt。
```

#### 3.4.3 DFX 设计

##### Design for Debuggability

需要输出可定位问题的中间数据：

```text
1. workload_manifest.json
2. metrics_before.json
3. metrics_after_warmup.json
4. metrics_after_hot.json
5. per_dp_hit_rate.json
6. perf_summary.json
7. diagnosis.json
```

##### Design for Reliability

```text
1. metrics 拉取失败时重试；
2. endpoint 不可达时标记 status；
3. counter 回退时识别服务重启；
4. queries_delta 为负时标记 invalid_metrics；
5. 单节点失败不影响其他节点统计；
6. 全局结果中标注缺失节点数量。
```

##### Design for Observability

```text
1. 每个阶段输出开始/结束日志；
2. 每次 metrics 拉取输出 endpoint 和状态；
3. 每个 DP 域输出 before/after/delta；
4. 输出 workload 生成摘要；
5. 输出理论与实际命中率 gap。
```

##### Design for Extensibility

```text
1. 后端 metrics adapter 插件化；
2. workload generator 插件化；
3. result exporter 插件化；
4. topology manager 支持扩展；
5. diagnosis rule 支持新增规则。
```

##### Design for Testability

```text
1. 单测覆盖命中率差分计算；
2. 单测覆盖多 DP 加权聚合；
3. 单测覆盖 metrics 文本解析；
4. 单测覆盖 random/text/multi-prefix 数据生成；
5. 集成测试覆盖 vLLM mock metrics；
6. E2E 测试覆盖实际 vLLM 服务。
```

------

### 3.5 编程与调用设计

#### 3.5.1 编程模型基本设计

整体采用插件式编程模型：

```text
PrefixCacheBenchmark
  ├─ PrefixCacheConfig
  ├─ WorkloadGenerator
  ├─ BenchmarkRunner
  ├─ MetricsCollector
  ├─ HitRateAnalyzer
  ├─ PerformanceAnalyzer
  ├─ DiagnosisEngine
  └─ ResultExporter
```

##### 核心类设计

```python
class PrefixCacheConfig:
    mode: str
    request_count: int
    prefix_len: int
    suffix_len: int
    output_len: int
    num_prefixes: int
    repeat_rate: float
    repeat_mode: str
    shuffle: bool
    seed: int
    tokenizer_path: str
    source_dataset: str
    dataset_path: str


class PrefixWorkloadGenerator:
    def generate(self, config: PrefixCacheConfig) -> Workload:
        pass


class MetricsCollector:
    def collect(self, topology: TopologyConfig) -> MetricsSnapshot:
        pass


class HitRateAnalyzer:
    def analyze(
        self,
        before: MetricsSnapshot,
        after: MetricsSnapshot
    ) -> HitRateResult:
        pass


class PrefixCacheBenchmark:
    def run(self, config: PrefixCacheConfig) -> PrefixCacheResult:
        pass
```

##### Workload 数据结构

```python
class WorkloadRequest:
    request_id: str
    prefix_id: str
    prompt: str
    input_tokens: int
    prefix_tokens: int
    suffix_tokens: int
    output_tokens: int
    expected_hit_tokens: int


class Workload:
    requests: list[WorkloadRequest]
    manifest: dict
```

##### Metrics 数据结构

```python
class DPMetrics:
    dp_id: str
    endpoint: str
    prefix_cache_queries: int
    prefix_cache_hits: int
    external_prefix_cache_queries: int
    external_prefix_cache_hits: int
    kv_cache_usage_perc: float
    status: str


class MetricsSnapshot:
    timestamp: str
    dp_metrics: list[DPMetrics]
```

------

#### 3.5.2 接口定义与设计

##### CLI 接口

###### 随机公共前缀测试

```bash
ais_bench \
  --mode perf \
  --datasets synthetic_prefix_cache \
  --prefix-cache-mode random_prefix \
  --request-count 1000 \
  --prefix-len 1024 \
  --suffix-len 256 \
  --output-len 128 \
  --num-prefixes 1 \
  --seed 42 \
  --metrics-endpoints http://10.0.0.1:8000/metrics
```

###### 真实文本公共前缀测试

```bash
ais_bench \
  --mode perf \
  --datasets synthetic_prefix_cache \
  --prefix-cache-mode text_prefix \
  --source-dataset gsm8k \
  --dataset-path /data/gsm8k.jsonl \
  --tokenizer-path /models/Qwen \
  --request-count 500 \
  --prefix-len 2048 \
  --suffix-len 256 \
  --output-len 128
```

###### 多公共前缀测试

```bash
ais_bench \
  --mode perf \
  --datasets synthetic_prefix_cache \
  --prefix-cache-mode prefix_repetition \
  --request-count 600 \
  --prefix-len 2048 \
  --suffix-len 512 \
  --num-prefixes 3 \
  --shuffle true \
  --seed 42
```

###### 多 DP 域测试

```bash
ais_bench \
  --mode perf \
  --datasets synthetic_prefix_cache \
  --prefix-cache-mode prefix_repetition \
  --request-count 1000 \
  --prefix-len 1024 \
  --suffix-len 256 \
  --num-prefixes 2 \
  --topology-file topology.yaml \
  --collect-prefix-cache-metrics true
```

##### 配置文件接口

```yaml
prefix_cache:
  enable: true
  mode: prefix_repetition
  request_count: 1000
  prefix_len: 1024
  suffix_len: 256
  output_len: 128
  num_prefixes: 2
  repeat_rate: 1.0
  repeat_mode: group
  shuffle: true
  seed: 42
  tokenizer_path: /models/Qwen
  source_dataset: gsm8k
  dataset_path: /data/gsm8k.jsonl
  save_generated_dataset: true

execution:
  enable_warmup: true
  enable_cold_run: true
  enable_hot_run: true
  num_warmups: 0

topology:
  mode: multi_dp
  dp_domains:
    - dp_id: dp0
      endpoint: http://10.0.0.1:8000
      metrics_endpoint: http://10.0.0.1:8000/metrics
    - dp_id: dp1
      endpoint: http://10.0.0.2:8000
      metrics_endpoint: http://10.0.0.2:8000/metrics

result:
  output_dir: ./outputs/prefix_cache
  formats:
    - json
    - csv
    - markdown
```

##### Python API

```python
from ais_bench.prefix_cache import PrefixCacheBenchmark, PrefixCacheConfig

config = PrefixCacheConfig(
    mode="prefix_repetition",
    request_count=1000,
    prefix_len=1024,
    suffix_len=256,
    output_len=128,
    num_prefixes=2,
    shuffle=True,
    seed=42,
    metrics_endpoints=[
        "http://10.0.0.1:8000/metrics",
        "http://10.0.0.2:8000/metrics"
    ]
)

benchmark = PrefixCacheBenchmark(config)
result = benchmark.run()

print(result.global_hit_rate)
print(result.dp_domains)
```

##### Metrics Adapter 接口

```python
class BackendMetricsAdapter:
    def parse(self, metrics_text: str) -> dict:
        raise NotImplementedError

    def get_prefix_cache_queries(self, parsed: dict) -> int:
        raise NotImplementedError

    def get_prefix_cache_hits(self, parsed: dict) -> int:
        raise NotImplementedError

    def get_external_prefix_cache_queries(self, parsed: dict) -> int:
        return 0

    def get_external_prefix_cache_hits(self, parsed: dict) -> int:
        return 0
```

##### Result Exporter 接口

```python
class ResultExporter:
    def export_json(self, result: PrefixCacheResult, output_path: str):
        pass

    def export_csv(self, result: PrefixCacheResult, output_path: str):
        pass

    def export_markdown(self, result: PrefixCacheResult, output_path: str):
        pass
```

------

#### 3.5.3 编程手册设计

##### 快速开始：单公共前缀测试

1. 启动带 prefix cache 的 vLLM 服务。
2. 确认 `/metrics` 可访问。
3. 执行 AISBench prefix cache 测试命令。
4. 查看输出报告。

示例：

```bash
ais_bench \
  --mode perf \
  --datasets synthetic_prefix_cache \
  --prefix-cache-mode random_prefix \
  --request-count 1000 \
  --prefix-len 1024 \
  --suffix-len 256 \
  --output-len 128 \
  --num-prefixes 1 \
  --metrics-endpoints http://127.0.0.1:8000/metrics
```

##### 快速开始：多 DP 域测试

1. 配置 `topology.yaml`。
2. 确认所有 DP 域 metrics endpoint 可访问。
3. 执行测试。
4. 查看 per-dp hit rate。

示例 topology：

```yaml
topology:
  mode: multi_dp
  dp_domains:
    - dp_id: dp0
      metrics_endpoint: http://10.0.0.1:8000/metrics
    - dp_id: dp1
      metrics_endpoint: http://10.0.0.2:8000/metrics
```

执行：

```bash
ais_bench \
  --mode perf \
  --datasets synthetic_prefix_cache \
  --prefix-cache-mode prefix_repetition \
  --request-count 1000 \
  --prefix-len 1024 \
  --suffix-len 256 \
  --num-prefixes 2 \
  --topology-file topology.yaml
```

##### 结果解读

###### 情况一：命中率符合预期

```text
theoretical_hit_rate = 0.95
measured_hit_rate = 0.92
hit_rate_gap = 0.03
```

说明 Prefix Cache 基本正常生效。

###### 情况二：整体命中率低

```text
theoretical_hit_rate = 0.95
measured_hit_rate = 0.30
```

可能原因：

```text
1. Prefix Cache 未开启；
2. prefix token 不一致；
3. chat template 不一致；
4. cache 容量不足；
5. block 粒度导致命中偏低；
6. metrics 采集异常。
```

###### 情况三：部分 DP 域异常

```text
dp0_hit_rate = 0.91
dp1_hit_rate = 0.12
```

可能原因：

```text
1. dp1 未被 warmup；
2. 请求路由不均；
3. dp1 cache 被驱逐；
4. dp1 prefix cache 未开启；
5. dp1 metrics endpoint 配置错误。
```

##### 常见问题

###### Q1：为什么理论命中率高，实际命中率低？

理论命中率只代表 workload 中可复用前缀比例，实际命中率还受服务端实现、block 粒度、cache 容量、DP 路由、warmup 覆盖、metrics 口径等因素影响。

###### Q2：为什么随机 token 也能命中？

Prefix Cache 判断的是 token ID 前缀是否完全一致，不判断文本语义。随机 token 只要作为公共前缀被多条请求复用，就可以命中。

###### Q3：为什么不能直接平均多个 DP 域命中率？

因为不同 DP 域承载的 queries_delta 不同。全局命中率必须按查询量加权：

```text
global_hit_rate = sum(hits_delta) / sum(queries_delta)
```

###### Q4：PD 分离场景应该采 P 节点还是 D 节点？

Prefix Cache 主要节省 prefill 计算，因此优先采 P 节点指标。D 节点指标用于辅助分析 decode 性能，不应将 D 节点缺失 prefix cache metrics 误判为异常。

------

## 4. 缺点和风险

### 4.1 理论命中率与实际命中率存在天然差距

即使 workload 设计合理，实际命中率也可能低于理论值，原因包括：

```text
1. 首次请求冷启动；
2. KV Cache block 粒度；
3. 不满 block 的 prefix 片段无法完整命中；
4. cache eviction；
5. DP 路由不稳定；
6. 多实例 cache 不共享；
7. chat template 改变 token 序列；
8. tokenizer 映射变化。
```

因此报告必须同时输出 theoretical_hit_rate 和 measured_hit_rate，不能只输出单一命中率。

### 4.2 多 DP 域下无法强制路由

如果后端没有提供请求到 DP 域的强制路由能力，AISBench 只能通过 metrics 判断每个 DP 域是否参与了测试，无法保证每个 prefix 都被预热到每个 DP 域。

缓解措施：

```text
1. 增加 warmup 请求数量；
2. warmup 后检查每个 DP 域 queries_delta；
3. 输出未覆盖 DP 域告警；
4. 支持未来接入 cache-aware router 或 endpoint pinning。
```

### 4.3 Metrics 命名存在后端差异

不同推理后端可能使用不同 metrics 名称和统计口径。例如有的统计 token，有的统计 block，有的输出最近窗口 hit rate，有的输出累计 counter。

缓解措施：

```text
1. 引入 BackendMetricsAdapter；
2. 结果中记录 backend 和 metric_unit；
3. 不同后端单独定义指标映射；
4. 报告中明确统计口径。
```

### 4.4 真实文本前缀存在隐私风险

真实业务数据作为 prefix 生成 workload 时，可能包含敏感信息。

缓解措施：

```text
1. 默认不在报告中输出 prompt 原文；
2. 输出 hash 与长度；
3. 支持脱敏；
4. 支持 save_prompt 显式开关。
```

### 4.5 测试结果易受环境影响

Prefix Cache 测试结果可能受并发、缓存容量、请求顺序、服务负载、其他业务请求干扰。

缓解措施：

```text
1. 固定 seed；
2. 保存 workload manifest；
3. 记录环境配置；
4. 建议独占环境测试；
5. 支持多轮重复测试输出均值和方差。
```

### 4.6 外部 KV Cache / MemCache 场景复杂

外部 KV Cache 的命中率与本地 HBM prefix cache 命中率口径不同，且可能存在跨节点传输、网络延迟、池化策略影响。

缓解措施：

```text
1. 分开输出 hbm_hit_rate 与 external_hit_rate；
2. 不混淆本地和外部 cache 指标；
3. 报告中明确 cache source；
4. 后续增加外部 cache 延迟指标。
```

------

## 5. 现有技术

### 5.1 vLLM Benchmark

vLLM benchmark 已覆盖多类 prefix cache 测试场景：

```text
1. random prefix：通过固定随机公共前缀长度构造共享前缀；
2. sonnet / ShareGPT / custom dataset：支持真实文本或自定义数据；
3. prefix repetition：支持 prefix_len、suffix_len、num_prefixes、output_len；
4. metrics：通过 prefix_cache_queries / prefix_cache_hits 计算命中率。
```

对 AISBench 的启示：

```text
1. Workload 生成能力要标准化；
2. 不能只支持单公共前缀；
3. 需要支持多 prefix 分组；
4. 需要把服务端 metrics 纳入结果；
5. 需要用命中率解释 TTFT 和 prefill 收益。
```

### 5.2 AISBench 现有 synthetic 数据集

AISBench 现有 synthetic 数据集支持：

```text
1. string 类型随机数据；
2. tokenid 类型随机 token；
3. RequestCount 控制请求数量；
4. RequestSize 控制单请求 token 数量；
5. PrefixLen 控制所有请求公共前缀 token 数量。
```

该能力可作为 Prefix Cache 测评能力建设的基础，但还需要扩展：

```text
1. 真实文本 prefix；
2. 多公共前缀；
3. repeat_rate；
4. shuffle；
5. warmup；
6. metrics 采集；
7. DP 域聚合；
8. 标准报告。
```

### 5.3 测试小工具 aisbench_auto_tools_prefix

测试人员基于 AISBench 封装的小工具已经补齐部分能力：

```text
1. 更丰富的命令行参数；
2. prefix cache 测试场景；
3. GSM8K 文本构造 prefix / suffix；
4. prefix_num 多公共前缀；
5. repeat_rate 控制理论可命中比例；
6. prefix_test 预热；
7. POD_INFO 配置多个 metrics endpoint；
8. HBM / external prefix cache hit rate 采集与计算。
```

后续建议将其作为 AISBench 上层应用集成：

```text
1. CLI 和场景模板保留在小工具层；
2. Workload 生成、metrics 采集、命中率分析下沉到 AISBench；
3. 输出结果对齐 AISBench 标准结果格式；
4. 内部部署特化配置通过 app 层封装。
```

### 5.4 其他推理服务后端

除 vLLM 外，MindIE、SGLang 等后端也可能支持类似 KV Cache 复用能力。AISBench 架构需保持后端适配扩展能力，通过 adapter 方式支持不同 metrics 名称和统计口径。

------

## 6. 未解决问题

### 6.1 是否需要支持强制路由到指定 DP 域？

当前方案通过 metrics 反推每个 DP 域是否参与测试，但不能保证请求一定打到指定 DP 域。后续需要评估是否接入路由层能力，实现：

```text
1. endpoint pinning；
2. prefix-aware routing；
3. cache-aware routing；
4. DP 域定向 warmup。
```

### 6.2 理论命中率如何精确计算？

理论命中率受以下因素影响：

```text
1. request_count；
2. num_prefixes；
3. prefix_len；
4. block_size；
5. 首次请求冷启动；
6. warmup 是否单独计算；
7. repeat_rate；
8. prefix 是否 block 对齐。
```

本次建设先输出可解释的理论命中率，并逐步引入 block_size 感知的精确理论命中率计算。

### 6.3 如何清理服务端 cache？

冷/热对照测试需要干净的冷缓存环境。目前可选方案包括：

```text
1. 重启服务；
2. 使用全新 prefix；
3. 调用后端 cache clear API，如果存在；
4. 通过超大 workload 触发 eviction。
```

不同方案对测试成本和准确性影响不同，需要进一步明确推荐实践。

### 6.4 如何统一不同后端 metrics 口径？

不同后端可能按 token、block、request 统计命中率。需要在结果中增加：

```text
metric_unit = token/block/request
backend = vllm/mindie/sglang
metric_source = prometheus/log/api
```

并在报告中明确说明。

### 6.5 外部 KV Cache 命中率如何与本地 HBM 命中率联动？

外部 KV Cache 命中后仍可能产生网络传输延迟，因此高 external_hit_rate 不一定等价于低 TTFT。后续需要补充：

```text
1. external cache lookup latency；
2. external cache transfer latency；
3. HBM hit 与 external hit 的分层收益；
4. cache pool 容量和 eviction 指标。
```

### 6.6 是否需要接入可视化平台？

命令行能力先输出 JSON / CSV / Markdown。平台化后可考虑接入 AISBench 看板，展示：

```text
1. hit_rate 趋势；
2. per_dp hit_rate 热力图；
3. TTFT 与 hit_rate 关联图；
4. cache usage 与 eviction 关联图；
5. 多次版本测试对比。
```

------

## 附录

### 附录 A：术语表

| 术语                 | 说明                                                  |
| -------------------- | ----------------------------------------------------- |
| Prefix Cache         | 复用相同前缀对应 KV Cache 的机制                      |
| KV Cache             | Transformer 推理中缓存的 Key / Value 张量             |
| Prefill              | 输入 prompt 的一次性计算阶段                          |
| Decode               | 逐 token 生成输出阶段                                 |
| TTFT                 | Time To First Token，首 token 延迟                    |
| TPOT                 | Time Per Output Token，单输出 token 平均耗时          |
| DP 域                | 数据并行推理副本形成的独立服务域，通常有独立 KV Cache |
| PD 分离              | Prefill 和 Decode 分离部署                            |
| HBM Cache            | 本地显存中的 KV Cache                                 |
| External Cache       | 外部 KV Cache / MemCache                              |
| Workload             | 一次评测发送给模型服务的请求集合                      |
| theoretical_hit_rate | 根据 workload 推算的理论命中率                        |
| measured_hit_rate    | 从服务端 metrics 采集计算出的实际命中率               |

### 附录 B：核心公式

#### 单节点命中率

```text
queries_delta = queries_after - queries_before
hits_delta = hits_after - hits_before
hit_rate = hits_delta / queries_delta
```

#### 多 DP 全局命中率

```text
global_hit_rate =
  sum(dp_hits_delta)
  /
  sum(dp_queries_delta)
```

#### 命中率差距

```text
hit_rate_gap =
  theoretical_hit_rate - measured_hit_rate
```

#### TTFT 收益

```text
ttft_improvement =
  (cold_ttft - hot_ttft)
  /
  cold_ttft
```

#### Prefill 吞吐收益

```text
prefill_throughput_improvement =
  (hot_prefill_throughput - cold_prefill_throughput)
  /
  cold_prefill_throughput
```

### 附录 C：需求清单

| 编号   | 需求                                      |
| ------ | ----------------------------------------- |
| AR-001 | 新增 synthetic_prefix_cache 数据集类型    |
| AR-002 | 支持 random_prefix 模式                   |
| AR-003 | 支持 text_prefix 模式                     |
| AR-004 | 支持 prefix_repetition 模式               |
| AR-005 | 支持 prefix_len / suffix_len / output_len |
| AR-006 | 支持 num_prefixes / repeat_rate / seed    |
| AR-007 | 支持 warmup + hot run 分阶段执行          |
| AR-008 | 支持 vLLM /metrics 采集                   |
| AR-009 | 支持 before / after 差分命中率计算        |
| AR-010 | 支持多 DP 域命中率分别计算                |
| AR011  | 支持全局加权聚合命中率                    |
| AR-012 | 支持 JSON / CSV / Markdown 输出           |
| AR-013 | 支持测试小工具作为上层应用调用            |
| AR-014 | 支持 PD 分离拓扑建模                      |
| AR-015 | 支持 external prefix cache hit rate       |
| AR-016 | 支持 shuffle / interleave 请求顺序        |
| AR-017 | 支持 block_size 感知理论命中率            |
| AR-018 | 支持 tokenizer 一致性校验                 |
| AR-019 | 支持异常诊断规则                          |
| AR-020 | 支持多轮重复测试均值 / 方差统计           |
| AR-021 | 支持结果看板接入                          |

### 附录 D：验收标准

#### 功能验收

```text
1. 能生成随机公共前缀 workload；
2. 能生成真实文本公共前缀 workload；
3. 能生成多公共前缀 workload；
4. 能执行 warmup + hot run；
5. 能采集服务端 prefix cache metrics；
6. 能输出 measured_hit_rate；
7. 能输出 per_dp_hit_rate；
8. 能输出 global_hit_rate；
9. 能输出 TTFT 收益；
10. 能生成标准 JSON / CSV / Markdown 报告；
11. 能支持 PD 分离场景下的 P/D 节点区分；
12. 能采集 external prefix cache 命中率；
13. 能识别低命中率 DP 域并输出诊断建议。
```

#### 正确性验收

```text
1. 单 DP 场景下，实际命中率与理论命中率差距在可解释范围内；
2. 多 DP 场景下，全局命中率使用 sum(hits_delta) / sum(queries_delta)；
3. metrics counter 重启或回退时能识别异常；
4. queries_delta = 0 时不误算为 0% 命中率；
5. PD 分离场景下不将 D 节点缺失 prefix cache metrics 判为失败；
6. theoretical_hit_rate、measured_hit_rate、hit_rate_gap 计算口径清晰；
7. warmup 后能够识别未覆盖的 DP 域；
8. tokenizer / chat template 不一致时能够给出提示或诊断信息。
```

#### 性能验收

```text
1. metrics 采集开销不应显著影响压测；
2. workload 生成支持至少 10 万请求规模；
3. 多 endpoint metrics 拉取支持并发；
4. 结果写入不阻塞主压测流程；
5. 失败节点不影响其他节点结果输出；
6. 多轮测试能够输出均值、方差和异常轮次；
7. 看板接入不影响命令行场景独立运行。
```

### 附录 E：推荐落地路径

#### 阶段一：核心能力落地

```text
1. 将测试小工具中稳定的 prefix workload 生成逻辑迁入 AISBench；
2. 新增 synthetic_prefix_cache 数据集类型；
3. 实现 random_prefix、text_prefix、prefix_repetition 三类 workload；
4. 实现 warmup + hot run 分阶段执行；
5. 实现 vLLM metrics collector；
6. 实现 before / after 差分命中率计算；
7. 实现多 DP 域命中率分别计算与全局聚合；
8. 实现 JSON / CSV / Markdown 输出。
```

#### 阶段二：分布式场景完善

```text
1. 引入 topology.yaml；
2. 支持多 DP 域指标采集；
3. 支持 PD 分离 P/D 节点区分；
4. 支持 external cache 指标；
5. 支持 shuffle / interleave 请求顺序；
6. 支持 block_size 感知理论命中率；
7. 增加异常诊断规则。
```

#### 阶段三：平台化与可视化

```text
1. 接入 AISBench 平台化任务管理；
2. 增加 Prefix Cache 测评看板；
3. 支持多版本对比；
4. 支持回归检测；
5. 支持长期趋势分析；
6. 展示 hit_rate、TTFT、Prefill Throughput、KV Cache Usage 的关联关系；
7. 支持 per-DP hit rate 热力图和异常节点提示。
```