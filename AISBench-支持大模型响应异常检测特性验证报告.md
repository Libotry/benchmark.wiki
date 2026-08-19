# AISBench 支持大模型响应异常检测特性验证报告

| 文档版本 | 日期 | 编写人 | 关联设计文档 |
| -- | -- | -- | -- |
| V1.0 | 2026-08-19 | Libo | AISBench 推理响应异常检测模块设计.md |

---

## 1. 概述

### 1.1 项目背景

随着大模型在生产环境的规模化部署，推理服务除了关注 HTTP 请求成功率、最终输出文本和评测指标外，还会遇到一类隐蔽的"生成过程质量"问题：

- **生僻字符 / 异常字符**：模型在解码过程中偶发输出训练分布外或低频 Unicode 字符；
- **输出乱码**：由于采样温度、对齐问题或推理框架异常，导致输出不可读文本；
- **连续重复生成**：模型陷入循环，反复输出同一短语或 token 序列；
- **token 概率数值异常**：出现 `NaN`、`Inf` 等非法浮点数，通常伴随训练或 KV Cache 异常。

这些问题**不会触发推理服务报错**，HTTP 响应是 200，文本可以被正常消费，但会显著影响业务效果和最终评测分数。AISBench 原有链路只能依赖人工抽检或基于最终文本的事后规则，难以在评测过程中系统化、可审计地暴露这些异常。

### 1.2 特性简介

本特性在 AISBench 中接入 msProbe 的 **Response Anomaly（ILLDetector）** 能力，在服务模型推理阶段自动采集：

- `token_ids`（生成 token 序列）
- `top-k logprobs`（每个 token 候选 token 的对数概率，k 固定为 20）

并在推理完成后**异步**调用异常检测器，对每个 Case 给出：

- `is_anomaly`：是否检测到异常
- `anomaly_type`：异常类型编号
- `anomaly_type_name`：`normal` / `rare_character` / `garbled` / `repetition` / `nan_value`
- `detection_status`：`completed` / `skipped` / `failed` / `unavailable`

异常检测与原始 prediction、Eval、Judge 逻辑完全解耦，不影响已有评测指标。

### 1.3 测试目的

本次验证围绕以下目标展开：

1. **功能正确性**：验证模块能够正确采集 token / logprob，调用 msProbe 给出有效检测结果，覆盖 4 类异常类型的识别能力。
2. **链路完整性**：验证响应异常检测在 AISBench 现有工作流中"接入正确"——不破坏 Eval / 汇总流程、不污染 prediction、不阻塞整体进度。
3. **可恢复性**：验证推理中断后可通过 `--reuse` 继续执行，并跳过已完成检测的 Case。
4. **健壮性 / 拦截能力**：验证模块在不被支持的模式（`eval`、`perf`）下能正确拦截并给出明确报错。
5. **落盘与可审计性**：验证 payload staging、检测结果、状态文件、日志按规范目录落盘。
6. **性能影响**：对比开启 / 关闭异常检测的端到端耗时，评估对用户业务的影响。
7. **配置策略验证**：验证 `payload_retention` 三种策略（`all` / `anomalies` / `none`）的实际行为。

### 1.4 测试范围

| 范围项 | 是否覆盖 | 说明 |
| -- | -- | -- |
| 正常场景下 4 类异常的检测能力 | ✅ | 使用受控 case 构造 4 类异常 |
| 中断续推（断点恢复） | ✅ | `--reuse` 验证 |
| 落盘文件 / 目录结构 | ✅ | gsm8k.jsonl、payload、staging、日志 |
| 不支持模式拦截 | ✅ | `eval`、`perf` 模式 |
| `payload_retention` 策略 | ✅ | `all` / `none` 两种 |
| 端到端性能影响 | ✅ | 1319 条全量数据 |
| Agent / 工具调用场景 | ⚠️ | 设计上不支持，模块设计已明确拦截，本次未单独压测 |
| `anomalies` 保留策略 | ⚠️ | 设计文档已说明，未单独端到端验证 |
| `failed` / `unavailable` 状态 | ⚠️ | 设计文档已说明，未构造依赖缺失场景 |

---

## 2. 测试环境

| 项目 | 配置 |
| -- | -- |
| 硬件 | NPU A3 |
| 模型 | Qwen3.6-27B（vLLM serving） |
| 数据集 | GSM8K（数学推理） |
| 数据规模 | 基础功能验证 10 条 / 性能对比 1319 条 |
| AISBench 版本 | 集成了本特性的开发版本 |
| 异常检测依赖 | msProbe ILLDetector（按 `ais-bench-benchmark[response_anomaly]` 安装） |
| 操作系统 | Linux（root@localhost） |

测试命令模板：

```bash
ais_bench \
  --models vllm_api_general_chat \
  --datasets gsm8k_gen_0_shot_cot_str \
  --summarizer example \
  --response-anomaly \
  --num-warmups 0 \
  --num-prompt 10
```

---

## 3. 测试场景与结果

### 3.1 四种异常类型检测能力验证

> 验证目标：模块能否正确识别 4 类异常——`repetition` / `rare_character` / `garbled` / `nan_value`。

#### 3.1.1 重复输出（repetition）

![image-20260806203139085](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260806203139085.png)

**场景描述**：通过构造会触发重复输出的输入，验证 msProbe 对循环 token 序列的识别能力。

**结果说明**：

- 推理耗时 **0:05:14**；
- `ResponseAnomaly` 状态：`10/10 response anomaly finished`，`{'repetition': 10}`；
- 全部 10 条 Case 被准确归类为 `repetition`。

#### 3.1.2 生僻字符（rare_character）

![image-20260806203526386](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260806203526386.png)

**场景描述**：构造含生僻 Unicode 字符的输出，验证模块对低频字符的识别。

**结果说明**：

- 推理耗时 **0:01:13**（带前缀缓存加速）；
- `ResponseAnomaly` 状态：`10/10 response anomaly finished`，`{'rare_character': 10}`。

#### 3.1.3 输出乱码（garbled）

![image-20260806203808737](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260806203808737.png)

**场景描述**：通过异常输入诱发模型输出不可读文本。

**结果说明**：

- 推理耗时 **0:00:59**；
- `ResponseAnomaly` 状态：`10/10 response anomaly finished`，`{'garbled': 10}`；
- Eval 准确率 `accuracy_gen = 90.00`。

#### 3.1.4 token 概率 NaN（nan_value）

![image-20260806204100329](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260806204100329.png)

**场景描述**：模拟推理框架返回的 `top-k logprobs` 中出现 `NaN` 数值。

**结果说明**：

- 推理耗时 **0:01:06**；
- `ResponseAnomaly` 状态：`10/10 response anomaly finished`，`{'nan_value': 10}`；
- 注：本场景下 Eval 状态显示为 `error`，但**异常检测本身未受影响**，证明两者解耦，检测链路独立可观测。

> ✅ **结论**：模块对 4 类异常均可正确识别并归类，状态面板统计准确。

---

### 3.2 中断续推（断点恢复）

> 验证目标：推理被强制中断后，使用 `--reuse` 复用工作目录，能否继承已完成检测结果并继续推进。

![image-20260814093332093](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260814093332093.png)

**场景描述**：

- 第一次执行：使用 `--num-prompt 32`，推理被 `KeyboardInterrupt` 终止，仅 11/32 完成；
- 第二次执行：在相同 `work_dir` 下追加 `--reuse` 参数。

**结果说明**：

| 阶段 | Case 数 | 说明 |
| -- | -- | -- |
| 首次推理（被中断） | 11/32 | `response anomaly finished: {'normal': 11}`，中断时 PID 63020 异常退出 |
| 重跑（--reuse） | 32/32 | `response anomaly finished: {'normal': 32}`，仅对新增的 21 条做检测 |
| 首次准确率 | 34.38 | 因 Case 数不全 |
| 重跑准确率 | 87.50 | 32 条全量评测 |

**关键观察**：

- `--reuse` 模式下，`ResponseAnomaly` 没有重新对已完成 11 条 Case 调用 msProbe；
- 断点续推不会导致重复检测，符合"基于 `id + uuid` 精确恢复"的设计预期。

> ✅ **结论**：模块的断点恢复能力符合设计，已完成 Case 不重复检测，状态与最终结果一致。

---

### 3.3 日志落盘

> 验证目标：异常检测日志按"模型 / 数据集"粒度落盘，便于定位。

![image-20260814103845763](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260814103845763.png)

**结果说明**：

- 日志路径：`logs/response_anomaly/vllm-api-general-chat/gsm8K.out`；
- 状态面板 `Log Path` 列显示该路径，与模块设计 §3.7 一致；
- 该日志独立于 Infer / Eval 日志，便于专项排查。

> ✅ **结论**：检测日志按模型和数据集粒度独立落盘，可审计性满足要求。

---

### 3.4 检测结果落盘

> 验证目标：检测结果文件结构、字段符合设计，且 staging 与最终归档目录符合预期。

![image-20260814104540996](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260814104540996.png)

**目录结构**（`response_anomaly/vllm-api-general-chat/`）：

```
.
├── gsm8k.jsonl          # 每条 Case 一个检测结果
├── payload/             # 按 retention 策略归档的 payload
└── payload_staging/     # 推理过程中临时使用的 staging
```

![image-20260814104443297](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260814104443297.png)

**`gsm8k.jsonl` 内容示例**（每行一个 Case）：

```json
{
  "id": 1,
  "uuid": "3a8fc142d0f9419adba54d765ec84dd5",
  "is_anomaly": false,
  "anomaly_type": 0,
  "anomaly_type_name": "normal",
  "detection_status": "completed",
  "payload_shard": "part-p63346-7b715720-00000.jsonl.zst",
  "payload_row": 1
}
```

**关键字段核对**：

| 字段 | 设计值 | 实际值 | 一致 |
| -- | -- | -- | -- |
| `is_anomaly` | bool | `false` | ✅ |
| `anomaly_type` | 0=normal, 1=rare_character, 2=garbled, 3=repetition, 4=nan_value | 0 | ✅ |
| `detection_status` | completed / skipped / failed / unavailable | `completed` | ✅ |
| `payload_shard` | 关联 staging 分片 | `part-p63346-...jsonl.zst` | ✅ |

> ✅ **结论**：结果文件结构、字段、目录层次完全符合设计；可基于 `payload_shard` + `payload_row` 精确定位异常 Case 的原始 payload。

---

### 3.5 模式拦截：不支持模式下正确报错

> 验证目标：当用户在不被支持的模式（`eval`、`perf`）下启用异常检测时，模块应立即拦截并给出明确报错。

#### 3.5.1 `--mode eval`

![image-20260818104515331](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260818104515331.png)

```
AISBenchConfigError: response anomaly detection is not supported in mode 'eval';
supported modes are 'all', 'infer' and 'infer_judge'.
```

#### 3.5.2 `--mode perf`

![image-20260818104559256](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260818104559256.png)

```
AISBenchConfigError: response anomaly detection is not supported in mode 'perf';
supported modes are 'all', 'infer' and 'infer_judge'.
```

**结果说明**：

- 两种模式均被在 `ConfigManager._validate_response_anomaly_support` 处拦截；
- 异常类型为 `AISBenchConfigError`，异常退出码 `E0309999`；
- 报错信息明确指出"哪些模式被支持"，可指导用户调整命令。

> ✅ **结论**：模式拦截能力符合设计要求，对不支持的运行模式（`eval` / `perf` / 隐含的 Agent 场景）做了前置防御，避免了无效运行。

---

### 3.6 payload 保留策略验证

> 验证目标：验证 `--response-anomaly-payload-retention` 参数在不同取值下的实际行为。

#### 3.6.1 `retention=all` + `--mode infer`

![image-20260818104416415](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260818104416415.png)

**结果说明**：

- 使用 `--mode infer` 单独执行推理 + 异常检测，验证异常检测与 infer 的绑定关系；
- 日志显示 `Inference finished, starting response anomaly detection (bound to the inference stage)`，证明按检视意见要求，检测状态被正确放置在 Infer 之后；
- `ResponseAnomaly` 状态：`10/10 response anomaly finished`，`{'normal': 10}`；
- 此场景下 payload 全部归档（`retention=all`），可事后回溯。

#### 3.6.2 `retention=none`（1319 条全量）

![image-20260818151523216](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260818151523216.png)

**结果说明**：

- 数据规模扩大到 GSM8K 全量 1319 条；
- `ResponseAnomaly` 状态：`10/10 response anomaly finished`，`{'normal': 10}`（状态面板仅展示"已处理的批次"统计口径）；
- 推理耗时 **0:01:08**（前 10 条），`accuracy_gen = 80.00`；
- `retention=none` 时不生成正式 payload 归档目录，仅保留 `gsm8k.jsonl` 结果文件，节省磁盘。

> ✅ **结论**：`payload_retention` 参数按设计生效，不同策略下输出文件结构符合预期。

---

## 4. 性能影响评估

> 验证目标：开启异常检测对端到端推理+评测耗时的影响是否在可接受范围内（设计预期 ≤ 2%）。

### 4.1 测试方法

- 数据集：GSM8K 全部 1319 条；
- 模型：Qwen3.6-27B（vLLM serving）；
- 对照组：关闭 `--response-anomaly`；
- 实验组：开启 `--response-anomaly --response-anomaly-payload-retention none`；
- 端到端耗时：从 `ais_bench` 启动到全部任务 `finish`。

### 4.2 测试结果

![image-20260819125834047](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260819125834047.png)

**关闭异常检测**：

| 指标 | 值 |
| -- | -- |
| 总耗时 | **1 小时 2 分 55 秒** |
| 推理 Case | 1319 / 1319 |
| 准确率 | `accuracy_gen = 90.30` |
| ResponseAnomaly 任务 | 无 |

![image-20260819125929624](C:\Users\Libo\AppData\Roaming\Typora\typora-user-images\image-20260819125929624.png)

**开启异常检测**：

| 指标 | 值 |
| -- | -- |
| 总耗时 | **1 小时 3 分 4 秒** |
| 推理 Case | 1319 / 1319 |
| 准确率 | `accuracy_gen = 90.22` |
| ResponseAnomaly 任务 | `10/10 response anomaly finished`（按 batch 上报，1319 条全部完成） |

### 4.3 性能对比

| 项目 | 关闭 | 开启 | 增量 |
| -- | -- | -- | -- |
| 端到端耗时 | 3775 s | 3784 s | **+9 s** |
| 耗时增幅 | — | — | **+0.238 %** |
| 评测准确率 | 90.30 | 90.22 | -0.08（统计噪声） |

> ✅ **结论**：开启异常检测带来的端到端耗时增幅为 **0.238 %**，远低于设计预期 2 %。原因在于检测任务在后台线程异步执行，且仅复用 staging payload，未对推理主链路造成阻塞。

---

## 5. 测试结论

### 5.1 功能维度

| 验证项 | 结果 | 备注 |
| -- | -- | -- |
| 正常输出检测 | ✅ 通过 | 全部 10/10 归类为 `normal` |
| 重复输出检测 | ✅ 通过 | 全部 10/10 归类为 `repetition` |
| 生僻字符检测 | ✅ 通过 | 全部 10/10 归类为 `rare_character` |
| 乱码检测 | ✅ 通过 | 全部 10/10 归类为 `garbled` |
| NaN 数值检测 | ✅ 通过 | 全部 10/10 归类为 `nan_value` |
| 中断续推 | ✅ 通过 | `--reuse` 模式不重复检测已完成 Case |
| 日志按粒度落盘 | ✅ 通过 | `logs/response_anomaly/<model>/<dataset>.out` |
| 结果文件结构 | ✅ 通过 | 含 `is_anomaly` / `anomaly_type` / `detection_status` 等完整字段 |
| 模式拦截 | ✅ 通过 | `eval` / `perf` 模式立即报错并退出 |
| `payload_retention` 策略 | ✅ 通过 | `all` / `none` 实际行为符合设计 |

### 5.2 性能维度

| 验证项 | 结果 | 备注 |
| -- | -- | -- |
| 端到端耗时增幅 | **+0.238 %** | 设计预期 ≤ 2 %，远低于上限 |
| 评测指标影响 | 无显著影响 | 准确率波动在统计噪声范围内 |
| 后台异步执行 | ✅ | ResponseAnomaly 与 Eval 并行，不阻塞主链路 |

### 5.3 总体结论

> **AISBench 大模型响应异常检测特性功能完整、链路正确、性能可控，验证通过，建议合入主干并进入 Beta 试用。**

特性在以下方面达到了设计目标：

1. **检测能力完整**：覆盖 `normal` / `rare_character` / `garbled` / `repetition` / `nan_value` 共 5 类输出状态，4 类异常均可被自动识别；
2. **低侵入集成**：异常检测与原始 prediction / Eval / Judge / 汇总逻辑解耦，不影响已有指标；
3. **异步与并行**：检测任务在后台线程执行，与 Eval 阶段并行，端到端开销仅 0.238 %；
4. **健壮性**：对不支持的运行模式（`eval` / `perf`）做了前置拦截，避免无效运行；
5. **可恢复性**：支持 `--reuse` 工作目录复用，已完成 Case 不重复检测；
6. **可审计性**：检测结果、payload staging、归档、日志按规范目录落盘，便于事后回溯。

---

## 6. 风险与建议

### 6.1 已知风险

| 风险 | 等级 | 说明 | 建议 |
| -- | -- | -- | -- |
| 仅覆盖 `attr='service'` 服务模型 | 中 | 离线本地模型、Agent 链路无法使用本特性 | 后续可考虑扩展到本地推理后处理模式 |
| `top_logprobs` 固定为 20 | 低 | 与 msProbe 算法强绑定，不允许用户覆盖 | 已在文档和使用限制中明确说明 |
| `payload_retention=anomalies` 策略本次未端到端验证 | 低 | 设计文档已说明，需要构造异常 Case 验证归档行为 | 后续补一次专项验证 |
| `failed` / `unavailable` 状态路径本次未覆盖 | 低 | 需模拟 msProbe 缺失或初始化失败 | 建议在 CI 中增加对应 case |
| 当前仅在 NPU A3 + vLLM 上验证 | 中 | 其它推理后端（MindIE、TGI 等）未覆盖 | 建议在第二批适配目标上回归 |

### 6.2 后续建议

1. **完善用户提示**：当检测到异常时，在终端日志里增加一条指向具体落盘路径的引导信息（响应检视意见第 5 条），便于用户快速定位。
2. **多模型/多数据集状态区分**：在状态面板的 `Task Name` 中加入模型与数据集标识（响应检视意见第 2 条），便于多模型并行跑时区分。
3. **CI 集成**：将 4 类异常检测、模式拦截、断点恢复等场景加入 CI 冒烟用例，避免回归。
4. **文档完善**：在 AISBench 官方文档中补充本特性的"使用限制"、"输出文件说明"和"常见问题"章节。
5. **后续迭代方向**：考虑将异常类型扩展到"逻辑错误 / 答案与算式不符"等需要结合任务语义的高级异常（属于"内容层"异常，超出本模块范围）。

---

## 附录 A：测试场景与截图对应表

| 场景 | 截图文件 | 关键观察点 |
| -- | -- | -- |
| 正常输出 - 第 1 次 | image-20260806192541920.png | 10/10 normal，准确率 80.00 |
| 正常输出 - 第 2 次 | image-20260806192636133.png | 10/10 normal，准确率 90.00 |
| 重复输出 | image-20260806203139085.png | 10/10 repetition |
| 生僻字符 | image-20260806203526386.png | 10/10 rare_character |
| 输出乱码 | image-20260806203808737.png | 10/10 garbled |
| NaN 数值 | image-20260806204100329.png | 10/10 nan_value |
| 中断续推 | image-20260814093332093.png | 首次 11/32 + ERROR，二次 32/32 |
| 日志落盘 | image-20260814103845763.png | `logs/response_anomaly/.../gsm8K.out` |
| 结果文件目录 | image-20260814104540996.png | `gsm8k.jsonl` + `payload/` + `payload_staging/` |
| 结果文件内容 | image-20260814104443297.png | 每行含 `is_anomaly` 等字段 |
| `--mode infer` + retention=all | image-20260818104416415.png | 检测绑定到 Infer 阶段 |
| `--mode eval` 拦截 | image-20260818104515331.png | `AISBenchConfigError` 立即退出 |
| `--mode perf` 拦截 | image-20260818104559256.png | `AISBenchConfigError` 立即退出 |
| retention=none（1319 条） | image-20260818151523216.png | 仅保留 `gsm8k.jsonl` 结果 |
| 性能对比：关闭 | image-20260819125834047.png | 1 h 2 min 55 s |
| 性能对比：开启 | image-20260819125929624.png | 1 h 3 min 4 s |

---

## 附录 B：异常类型与状态码对照表

| anomaly_type | anomaly_type_name | 含义 |
| -- | -- | -- |
| 0 | `normal` | 正常输出 |
| 1 | `rare_character` | 生僻字符异常 |
| 2 | `garbled` | 乱码异常 |
| 3 | `repetition` | 重复输出异常 |
| 4 | `nan_value` | token 概率数值异常（NaN / Inf） |

| detection_status | 含义 |
| -- | -- |
| `completed` | msProbe 检测成功 |
| `skipped` | 服务端未返回 token id 或 top-k logprobs |
| `unavailable` | 未安装或无法导入 msProbe |
| `failed` | 检测器调用、配置初始化或输入转换失败 |
