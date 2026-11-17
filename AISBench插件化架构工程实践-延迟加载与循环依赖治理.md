# AISBench插件化架构工程实践：基于延迟加载机制解决循环依赖与扩展性问题

> **分类：** 软件工程实践 / 架构设计 / 缺陷治理  
> **关键词：** Python、Registry、Entry Points、延迟加载、循环导入、单元测试  
> **真实工程依据：** [AISBench PR #561](https://github.com/AISBench/benchmark/pull/561)，2026年9月22日合入

## 一、背景：不断扩展的Benchmark如何避免核心工程膨胀

AISBench作为大模型精度与性能评测框架，需要持续接入新的模型服务、测评数据集、推理客户端和指标计算模块。如果每项新能力都通过修改核心代码实现，就会增加模块耦合、版本维护和回归测试成本。

AISBench采用**Registry注册器 + Python Entry Points**机制扩展组件。插件包通过标准接口注册模型、数据集、客户端等类型，框架按照配置动态查找对应实现。这符合软件工程中的开闭原则（对扩展开放，尽量避免修改稳定核心）。

但插件化不只是“能注册新的类”。如果框架发现插件时立即导入插件业务代码，就可能在核心模块尚未完成初始化时触发循环导入。本案例基于AISBench已合入的 [PR #561](https://github.com/AISBench/benchmark/pull/561)，复盘这类问题的治理方案。

## 二、原始架构：Registry与Entry Points的协作

核心注册器定义在 [`ais_bench/benchmark/registry.py`](https://github.com/AISBench/benchmark/blob/master/ais_bench/benchmark/registry.py)：

```python
MODELS = Registry('model', locations=get_locations('models'))
LOAD_DATASET = Registry('load_dataset', locations=get_locations('datasets'))
CLIENTS = Registry('client', locations=get_locations('clients'))
```

插件通过 `setup.py` 声明Entry Points：

```python
entry_points={
    'ais_bench.benchmark_plugins': [
        'example_plugin = ais_bench_plugin_example_pkg',
    ],
}
```

插件中的扩展类可使用装饰器注册：

```python
from ais_bench.benchmark.registry import MODELS

@MODELS.register_module()
class ExampleModel:
    pass
```

这里的 `ExampleModel` 仅用于解释注册模式；真实的示例模型会继承AISBench相应模型基类，具体可见 [`plugin_examples`](https://github.com/AISBench/benchmark/tree/master/plugin_examples)。

## 三、真实问题：插件“探测”阶段过早执行模块代码

PR #561之前，插件发现过程在获得Entry Point后会主动导入目标子模块：

```python
pkg = entry_point.load()
custom_loc = f'{pkg.__name__}.{module_dir}'
try:
    __import__(custom_loc, fromlist=['*'])
    locations.append(custom_loc)
except ImportError:
    continue
```

这种实现同时承担两个职责：**确认插件是否提供组件**和**执行插件模块代码**。

但插件模块通常会反向导入核心注册器，形成以下依赖闭环：

```text
registry.py初始化
    └── 发现插件
          └── 直接import插件models
                └── 执行@MODELS.register_module()
                      └── 重新访问registry.MODELS
                            └── 可能遇到尚未完全初始化的模块
```

其根因不是简单的“import写法不规范”，而是**发现阶段的副作用**和**框架/插件之间的初始化时序耦合**。

原方案捕获 `ImportError` 后跳过插件，还可能掩盖真实依赖错误，使用户看到的是“组件找不到”，而非明确的插件导入故障。

## 四、改进方案：发现只登记位置，使用时才加载

核心设计原则：

> **Discovery ≠ Import。插件探测只判断是否提供组件；真正加载交由注册器在需要时完成。**

### 4.1 文件系统级存在性判断

PR新增 `_submodule_exists()`：

```python
import os.path as osp

def _submodule_exists(pkg, module_dir):
    """判断包下是否包含目标子包或Python模块；不导入目标子模块。"""
    rel = module_dir.replace('.', osp.sep)
    for base in getattr(pkg, '__path__', None) or []:
        if osp.isdir(osp.join(base, rel)) or osp.isfile(
            osp.join(base, rel + '.py'
        ):
            return True
    return False
```

这个设计同时覆盖三种情形：

- 目录式子包：`models/`、`datasets/`；
- 单文件模块：`metrics.py`；
- 多级子路径：`openicl.icl_inferencer`。

`getattr(pkg, '__path__', None) or []` 还兼容非包对象或缺失 `__path__` 的场景，避免在探测阶段直接异常退出。

这里的“无导入”指**不导入被检查的子模块**。`entry_point.load()` 本身仍会加载插件顶层入口，因此插件包顶层 `__init__.py` 仍须保持轻量。

### 4.2 只登记Location

优化后的主体逻辑：

```python
def get_plugin_locations(module_dir):
    locations = []
    try:
        for entry_point in entry_points().select(
            group='ais_bench.benchmark_plugins'
        ):
            try:
                pkg = entry_point.load()
                if _submodule_exists(pkg, module_dir):
                    locations.append(f'{pkg.__name__}.{module_dir}')
            except Exception:
                continue
    except Exception:
        pass
    return locations
```

**变更前：** `__import__(custom_loc, fromlist=['*'])` 直接执行插件子模块代码。  
**变更后：** `_submodule_exists(pkg, module_dir)` 仅检查模块路径并记录Location。

### 4.3 核心Registry初始化完成，再追加插件Location

在所有Registry对象构建完成后，统一调用：

```python
_registry._locations.extend(get_plugin_locations(_module_dir))
```

后续通过MMEngine Registry查找组件时，再利用注册器的Location机制进行惰性导入。这使“查找组件是否存在”与“执行组件注册和实例化”拥有明确边界。

新流程：

```text
安装插件
  → Entry Points发现插件顶层包
  → 检查目标子包/模块路径
  → 登记Registry Location
  → 框架完成初始化
  → 业务按需查找组件
  → MMEngine导入目标插件子模块
  → 执行装饰器注册并实例化
```

它解决的是**初始化阶段的依赖顺序问题**，并不等于支持运行期间热安装、卸载插件。

## 五、为什么这是软件工程设计而不是简单的Bug修复

| 工程维度 | 原方案风险 | 改进后的价值 |
|---|---|---|
| 模块耦合 | 探测阶段直接执行插件业务代码 | 发现与执行解耦 |
| 初始化时序 | 循环导入可能导致启动失败 | 避免提前导入目标子模块 |
| 扩展性 | 新插件易暴露导入顺序问题 | 插件通过Entry Points与Location扩展 |
| 可测试性 | 验证探测依赖真实导入效果 | 可用临时文件系统和Mock验证 |
| 故障隔离 | 一个异常入口可能影响流程 | 单个异常入口可被跳过 |

需要进一步完善的一点：当前异常捕获对插件加载失败采用跳过处理。实际生产环境建议增加结构化日志，记录插件标识、失败原因和对应组件类型，避免“容错”演化为“静默失效”。

## 六、自动化回归测试：如何证明探测和加载真的解耦

PR #561同步更新 [`tests/UT/test_registry.py`](https://github.com/AISBench/benchmark/blob/master/tests/UT/test_registry.py)，包含如下验证思路。

### 6.1 目录、文件及多级路径兼容性

```python
with tempfile.TemporaryDirectory() as tmpdir:
    root = Path(tmpdir)
    (root / 'models').mkdir()
    (root / 'metrics.py').touch()
    (root / 'openicl' / 'icl_inferencer').mkdir(parents=True)
    pkg = SimpleNamespace(__path__=[tmpdir])

    assert _submodule_exists(pkg, 'models')
    assert _submodule_exists(pkg, 'metrics')
    assert _submodule_exists(pkg, 'openicl.icl_inferencer')
    assert not _submodule_exists(pkg, 'datasets')
```

### 6.2 探测阶段不执行子模块导入

在模拟Entry Points的受控测试中，检查插件探测不再直接调用Python导入：

```python
with patch('builtins.__import__') as mock_import:
    locations = get_plugin_locations('models')

mock_import.assert_not_called()
```

### 6.3 异常插件不阻断其他插件

通过Mock构造 `entry_point.load()` 抛出 `RuntimeError` 的场景，验证健康插件的位置仍可被记录。该测试验证的是探测阶段的基本容错，不代表已建立完整的插件健康诊断体系。

### 6.4 集成验证建议

除单元测试之外，可以利用官方插件示例验证基本集成链路：

```bash
# 在AISBench仓库根目录执行
pip install -e ./ --use-pep517
pip install -e ./plugin_examples

# 确保测试依赖已安装
python -m pytest tests/UT/test_registry.py -q

# 验证插件类可以通过注册器获取
python -c "from ais_bench.benchmark.registry import MODELS; assert MODELS.get('ExampleModel') is not None"
```

如需验证完整性能链路，需准备示例配置对应的模型服务，然后执行：

```bash
ais_bench plugin_examples/config_example/perf_example.py --mode perf --debug
```

这些是可复现的测试建议，具体运行仍以实际环境和依赖安装结果为准。

## 七、形成可复用的软件工程规范

建议对今后的AISBench插件扩展明确以下规则：

1. **插件发现和导入分离**：发现阶段仅检查入口及物理模块位置，不主动运行目标业务模块。
2. **顶层初始化轻量**：插件包 `__init__.py` 避免导入复杂运行时依赖。
3. **统一接口和Registry**：新模型、数据集和客户端使用对应基类及注册器。
4. **每类插件至少有一个可隔离测试**：覆盖存在、不存在、异常入口与完整加载。
5. **发现失败应可诊断**：在容错前提下记录插件名和失败原因。
6. **显式治理命名覆盖**：当前 `Registry.register_module()` 默认 `force=True`，第三方插件应明确命名规范，避免无意覆盖既有实现。

## 八、总结

AISBench PR #561的意义不止是改掉一处导入语句，而是将插件架构中的**组件发现、加载、初始化和异常处理**重新划清边界。插件化设计是否成功，不仅取决于能否动态注册组件，更取决于插件与核心框架能否在清晰的依赖和测试边界下独立演进。

**核心结论：插件发现不应该附带执行业务代码的副作用；通过发现与加载解耦，可以显著降低初始化时序耦合风险，提升扩展架构的可维护性和可测试性。**

## 参考实现

1. [AISBench/benchmark开源仓库](https://github.com/AISBench/benchmark)
2. [PR #561：通过物理包检查优化插件导入](https://github.com/AISBench/benchmark/pull/561)
3. [registry.py](https://github.com/AISBench/benchmark/blob/master/ais_bench/benchmark/registry.py)
4. [tests/UT/test_registry.py](https://github.com/AISBench/benchmark/blob/master/tests/UT/test_registry.py)
5. [插件开发指南及样例](https://github.com/AISBench/benchmark/tree/master/plugin_examples)

> **说明：** 本文为已合入开源PR的软件工程复盘，未针对该PR独立测得具体性能提升百分比；文中附加的工程规范属于总结与建议。
