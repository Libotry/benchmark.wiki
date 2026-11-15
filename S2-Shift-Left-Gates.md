# 把 PR 门禁搬到本地：11 类检查、6 条原则，和一次 20~40 分钟的往返

## 一、导语

门禁（合并前必须通过的自动检查）的真正成本不在"查得严"，而在"回得晚"。AISBench 的合并前判定一共 11 类，其中 7 类不需要跑任何东西、读一眼仓库就能判；上游 PR #653 的 checks 摘要里其实只有 8 个条目，真正需要执行的只有 2 个；而一次往返要 20 到 40 分钟——写代码、commit、push、开 PR、等自托管 runner 排队、拿到失败、改、再来一轮。这篇文章讲我为缩短这段路写的一份设计稿：怎样把这 11 类判定按"可前移 / 须真跑 / 只能远端"切开，用 6 条原则约束一个会写代码的 Agent 不许假装通过，以及为什么我坚持"判定逻辑只有一份"。先交代结果：这是 Draft v0.2，还没有实现。

## 二、问题：改一行，等两轮

典型的失败长这样：PR 提上去，`pr_run_test` 绿了，冒烟绿了，最后挂在 `PR Quality Gate` 上，理由一行——"无检视意见：请至少邀请一位 reviewer 提交检视意见"。或者更冤：commit 少了 `Signed-off-by:`，因为 `git commit -m` 比 `git commit -s` 少敲两个字符。

这类失败有个共同点：不需要读代码就能判。标题写成 `[Bugfix] Fix xxx`，不符合 `[type][scope]<subject>`；正文没写 `Fixes #651`；改了 `docs/source_zh_cn/develop_guide/contributing.md`，却没改 `docs/source_en/` 下那份；PR 正文里勾选行的字符串和 auto-label 的映射键差了两个字。每一条都是 1 行修正。

但 1 行修正的代价不是 1 行。改完要 commit、push。`PR Quality Gate` 的触发条件是 `pull_request_target` 的 `opened` 与 `synchronize`（`pr_quality_check.yml:14-21`），要么再推一个 commit，要么在评论里发 `/pr_check`。然后重新排队：`pr_run_test` 跑在 `[self-hosted, Linux, run]` 上，超时 20 分钟；冒烟跑在 `[self-hosted, Linux, smoke]` 上，超时 30 分钟，还挂在 `smoke-test-approval` 这个 environment 上等审批（`run_smoke_test_pr_and_daily.yml:20-24`）。自托管 runner（仓库自己维护、不是 GitHub 提供的执行机）什么时候空出来，不由 PR 作者决定。

不对称就藏在这里：

| check 条目 | 何时触发 | 配置里的上限 | 本地能否先判 |
|---|---|---|---|
| PR Quality Gate | `pull_request_target` 或 `/pr_check` | workflow 内未设 timeout | 五项中三项可本地判 |
| pr_run_test | `ais_bench/`、`tests/`、`plugins/`、`.agents/` 变更 | 20 min | 只能给子集结论 |
| run_smoke_test_cases | `ais_bench/benchmark/`、`smoke_tests/`、`plugins/prefix_cache/` 变更 | 30 min，另需环境审批 | 不能 |
| auto-label | PR 正文变化 | 无 | 能，纯字符串 |
| docs/readthedocs.org × 4 | 文档变更 | 外部构建 | 不能 |

8 个条目里只有 2 个真的需要执行。`auto-label` 是一次字符串包含，4 个 docs 是外部构建，`PR Quality Gate` 读的全是 API 元数据。可它们排在同一条队上，一起决定你多久之后才知道自己错了。

还有一个更软的代价：注意力。20 分钟的等待里你不会一直盯着 PR，会切去做别的事；通知回来的时候上下文已经冷了，重新把 diff 读回来的成本，常常比那 1 行修正本身高。

最麻烦的一类失败是等不到的。11 类判定里有 2 类在 8 个 check 里根本没有判定者：标题格式和 DCO（开发者原创声明，靠 commit 信息里的 `Signed-off-by:` 行表示）。`contributing.md:273-306` 写了 `[type][scope]<subject>` 和 8 个 `type` 取值，`:246-264` 写了 `git commit -s`，但没有任何 workflow 去读它们。这两项不靠 CI 报错，只靠 reviewer 手动指出——而 reviewer 未必每次都指出。

## 三、做法

### 3.1 第一步不是写脚本，是分堆

"全部本地化"是个假目标。我在设计里的第一步是分类，标准只有一条：这条判定需要什么证据才能下结论。

| 类别 | 项数 | 包含的门禁 | 需要的证据 |
|---|---|---|---|
| 本地可判定 | 7 | 体量、关联 Issue、UT 路径、DCO、标题、标签字符串、文档配对 | 本地 git 事实 + 已渲染的 PR 正文 |
| 须真跑 | 1 | 覆盖率 total/line ≥ 80、branch ≥ 60 | 全量 `coverage.json` |
| 只能远端 | 3 | ≥1 条 review、thread 全 resolve、RTD 构建与冒烟 | PR 状态、分支保护、外部构建 |

7 加 1 加 3 等于 11。这个加法本身就是设计：它明确告诉你哪 7 项今天就能在本地判完，哪 1 项必须真跑，哪 3 项永远只能等。注意"本地可判定"不等于"本地一定判得出来"，它只说明证据在本地——结论照样可能是 `UNKNOWN`，比如下面例子三里的标签文案漂移。

**例子一，为什么覆盖率不能本地判。** `tests/run_tests.py tests/UT/datasets --source-dirs ais_bench/benchmark/datasets` 是跑得起来的，它会给出 `datasets` 这一个目录的 line 与 branch 覆盖率。但这个数字证明不了 `pr_run_test` 会绿：CI 跑的是 `python3 tests/run_tests.py tests/UT -p 16`（`run-ut-on-pr-py.yml:41`），阈值是 total ≥ 80、line ≥ 80、branch ≥ 60 三个口径（`:66-86`），`tests/pytest.ini:69` 还有一道 `fail_under = 80`。子集覆盖率的分母是那个目录，total 的分母是全仓，两个数的分母不同。所以这份输出的判定值只能是 `UNKNOWN`，附一个 `scope=subset` 字段，不许写 `PASS`。

为什么不干脆本地跑全量？依赖太重。`requirements/runtime.txt` 里有 torch，`ais_bench/` 下 1099 个 `.py`。我数过 `tests/UT` 的 252 个 `.py`，只有 7 个直接 `import torch`，说明大部分子集跑得起来；但"装一遍全量依赖，换一个和 CI 同口径的数字"这笔账不划算——尤其它仍然不等于 CI 的机器与环境。

**例子二，为什么有些事本地永远推不出来。** `PR Quality Gate` 能不能阻断合入，不由 workflow 决定。文件头注释写得很清楚（`pr_quality_check.yml:9-13`）：这个 job 做的只是任一检查失败时调用 `core.setFailed()`，要真阻断，得由管理员在仓库 `Settings -> Branches` 里把它加进 Required status checks。也就是说，"门禁严不严"有一半在仓库设置里，本地代码读不到。这条事实决定了：即使本地 7 项全绿，也不能说"这个 PR 不会被拦"。

**例子三，本地可判的事也会被上游文案拖住。** auto-label（按 PR 正文勾选取类型标签）用 `prBody.includes('- [x] ' + type)` 做精确字符串包含（`auto_label_pr.yml:55-61`），而模板第 8 行写的是 `- [ ] CI/CD（持续集成/持续部署）`，映射键是 `CI/CD（流水线工程）`（`:43`）；第 11 行的 `Dependency（依赖项更新）` 对映射里的 `Dependency（依赖更新）`（`:46`）。两处不一致，勾了也拿不到标签。我的处理是只诊断、只告警，不改模板、不改 workflow、不顺手提修复 PR。理由是这类修复属于仓库维护，混进一次流程改造里，评审者会分不清哪些行为变了。

### 3.2 判定值只有四种，`PASS` 不许代表"没检查"

`gate_check`（本地预检脚本）只有四个判定值：`PASS`、`FAIL`、`UNKNOWN`、`NOT_APPLICABLE`（不适用，且必须给出适用性证据）。

| 判定值 | 含义 | 用错的后果 |
|---|---|---|
| PASS | 有命令输出或远端事实支持 | 若用来表示"没查"，全绿与全没查长得一样 |
| FAIL | 有反例证据 | 若被"知情继续"改成 PASS，等于取消门禁 |
| UNKNOWN | 证据不足，写清缺什么 | 若被当 FAIL，人会开始整体忽略报告 |
| NOT_APPLICABLE | 确定不适用，有证据 | 若当默认值，等于静默跳过 |

第一层就是这四个值本身：`UNKNOWN` 存在的唯一意义，是让"我不知道"有地方待着。没有它的系统里，"没查"只能挤进 `PASS` 或者 `FAIL`，两种都是谎。

第二层是 P1：状态不能自证。本地门禁通过必须绑 `git rev-parse HEAD` 的完整 SHA 和工作树是否 dirty；CI 通过必须绑 `gh pr view --json headRefOid` 的 SHA 等于本地 HEAD。差一个字符，结论作废重算，不允许"上一次是绿的"。

这不只是洁癖。周一上午 7 项全过，下午你改了一个测试文件再 push，那份上午的报告"看起来仍然是对的"：内容一字未改，结论已经错了。同一条规则也管 review：`review_head_sha` 固定，作者一 push，之前的检视结论立刻失效。

第三层，退出码不算状态。`gate_check.py` 的退出码只有三个含义：0 是没有已知 `FAIL`，1 是有 `FAIL`，2 是参数或环境错误（不在 git 仓库、base 不可达）。设计里专门写了一句：退出码 0 不代表可以晋级、可以推送、可以合入。因为"没有 FAIL"和"证据齐了"是两件事——`UNKNOWN` 不进退出码，但会进 `promotion_blockers`。

第四层是这条规则的脏活：判断 `PASS` 要有三个条件同时成立——有可复现的命令或远端事实、绑定了当前 head SHA、检查范围与 CI 的口径一致。缺任何一个就退到 `UNKNOWN`。反过来，`FAIL` 的门槛低得多：只要有一个反例就够。

这里有个容易被忽略的语义漏洞。review 门禁的判定是"至少存在 1 条已提交 review"，作者自己发一条 `COMMENTED` 也算（`pr_quality_check.yml:184-195`）。这是 GitHub 语义层面的缝，不是 bug。设计的处理不是"利用它"，而是在硬性禁止清单里写死：不得用自评凑过门禁，`review` action 不 approve、不 dismiss 他人 review。规则能被绕过，和"要不要绕过"是两个问题。

### 3.3 判定逻辑只有一份，DevFlow 只补写路径

这是我最想让人抄走的一条。

AISBench 的 `.agents/skills/` 里已经站着三个只读技能，都还开着 PR：`pr-checklist`（#656）做规范判定，自己的说明里就写着"不重复质量门禁"；`ci-failure-triage`（#659）做 CI 诊断，明确"不改代码、不动 CI"；`api-compat`（#660）做接口兼容核查。已合入的 `ascend-llm-deploy-eval` 是领域执行（部署、压测），带 90 多个脚本和 40 个单测。

| 技能 | 状态 | 性质 | 与 DevFlow 的关系 |
|---|---|---|---|
| ascend-llm-deploy-eval | 已合入 | 领域执行 | 目录约定与环境映射的参照 |
| pr-checklist #656 | open | 只读规范检查 | 复用其判定，不重写 |
| ci-failure-triage #659 | open | 只读 CI 诊断 | `ci` action 的诊断引擎 |
| api-compat #660 | open | 只读接口核查 | 无交集 |

缺口在表外：建分支、改代码、跑门禁、提 PR、回评论，写路径是空白。

所以定位不是"再做一个检查器"，而是"只补写路径，判定全部复用"。落到规则上是三条：标题正则、模板结构、DCO 判定以 `pr-checklist` 为准，DevFlow 只读它的结论；CI 失败归类以 `ci-failure-triage` 为准，DevFlow 只做"诊断之后的修与重跑"，#659 没合入时 `ci` 降级成"只归类、不给修法"；`approve` 与 `merge` 永不执行，`merge` 只输出核验清单。

为什么要为"不重复"单独立一条原则：重复判定的代价不是多写几百行，而是两份判定会分叉。模板文案改一次，两份正则里只有一份跟着改，于是"本地过了、CI 挂了"——恰好是本文开头要消灭的那种失败。判定只有一份，分叉就只剩一种可能：上游改了，下游必须重读。

顺带一个反例，说明"少做"比"多做"难。设计里有个 `merge` action，它读当前 head、适用检查、独立 review、未关闭的意见、能读到的治理规则，然后输出 `waiting`、`blocked`、`ready-to-merge` 三态之一。它连 `--execute` 都不提供。这不是"权限不足"推导出的临时降级，是确认过的产品边界：即使拿到写权限和"自主模式"授权，也不能合入。

### 3.4 六条原则，每条对应一类事故

| 原则 | 防的事故 | 落地检查 |
|---|---|---|
| P1 证据驱动，状态不可自证 | 引用"上次是绿的" | 每个状态绑命令输出；CI 绿绑 `headRefOid` |
| P2 action 边界刚性 | 顺手把下游也做了 | 前置不足返回 `blocked`，不隐式补跑 |
| P3 本地优先 | 本地判不了就写 PASS | 标 `UNKNOWN` 并写原因 |
| P4 人机权责分离 | 代签 DCO、自审自批 | DCO/CLA/Review/Merge 人类专属 |
| P5 幂等 + 写后回读 | 超时重试造出两个 PR | 先查事实，再重试一次，仍不确定就 `blocked` |
| P6 双语与编码第一类约束 | 只改中文、BOM 污染 diff | UTF-8 无 BOM；zh/en 成对；写后逐字回读 |

P5 值得展开一句。建 PR 的幂等（重复执行不产生额外副作用）键是 `head + base + repo`，检查方式是 `gh pr list --head <branch> --state all`。网络超时的时候，"重试"和"又建一个"只差一个动作，后者会留下两个 PR、两条队列、两份 review 记录。

P2 的例子是一次很常见的越界：手上只有一个 Issue、没有确认过的方案，却被要求"先把 PR 提出来"。设计的做法是返回 `blocked` 并说明缺的是方案，而不是顺手写一版代码。补跑上游看起来是帮忙，实际会让"方案是谁定的"这个问题永远没有答案。

P6 的例子更具体。`docs/source_zh_cn` 与 `docs/source_en` 各有 55 篇 `.md`，我按目录递归数过，两边相等。但数量相等证明不了一一对应，更证明不了内容同步，所以设计把路径配对和内容复核拆成两个判定：配对交给脚本，内容标 `UNKNOWN` 等人复核，并且不提供 `--skip-docs-parity` 这类开关。

## 四、证据

| 结论 | 证据 | 来源 |
|---|---|---|
| 一次往返 20~40 分钟，失败项常只需 1 行修正 | 痛点原文：写代码到拿到门禁失败再改，往返 20~40 分钟 | `aisbench-devflow-设计文档.md` §1.2 |
| 文档状态是 Draft v0.2，尚未实现 | 文档头表格："五项范围决策已确认，尚未实现" | `aisbench-devflow-设计文档.md` 文档头 |
| 体量上限是 1000，判断是严格大于 | `if (additions > 1000) failures.push('large_pr')` | `pr_quality_check.yml:161-163` |
| 关联 Issue 的正则比裸 `#N` 宽，含 `fixes/closes/relates to/ref` | `bodyIssueRef` 正则 + `closingIssuesReferences` | `pr_quality_check.yml:172-181` |
| review 门禁只要求"至少 1 条已提交 review"，不校验独立性、不绑 head | 按 `APPROVED/CHANGES_REQUESTED/COMMENTED` 过滤 | `pr_quality_check.yml:184-195` |
| thread 门禁在 thread 数为 0 时直接通过 | `if (threads.length > 0 && unresolved > 0)` | `pr_quality_check.yml:197-208` |
| UT 门禁：feature 必改 `tests/UT/`；bugfix 且 additions > 50 必改 | `needUT` 两分支 | `pr_quality_check.yml:210-237` |
| 覆盖率卡三个数：total ≥80、line ≥80、branch ≥60 | 三段阈值判断后 `exit 1` | `run-ut-on-pr-py.yml:66-86` |
| 第四道阈值在 pytest 配置里 | `fail_under = 80` | `tests/pytest.ini:69` |
| 冒烟 30 min、自托管、需环境审批 | `environment: smoke-test-approval`、`timeout-minutes: 30` | `run_smoke_test_pr_and_daily.yml:21-24` |
| auto-label 是精确字符串包含，区分大小写 | `prBody.includes('- [x] ' + type)` | `auto_label_pr.yml:55-61` |
| 模板与映射两处文案漂移 | 模板 `CI/CD（持续集成/持续部署）`、`Dependency（依赖项更新）` 对映射 `CI/CD（流水线工程）`、`Dependency（依赖更新）` | `pull_request_template.md:8,11`、`auto_label_pr.yml:43,46` |
| 合并阻断取决于分支保护，不由 workflow 决定 | 注释要求管理员加入 Required status checks | `pr_quality_check.yml:9-13` |
| UT 与源码的映射规则 | `tests/UT/<sub>` 对应 `ais_bench/benchmark/<sub>` | `tests/run_tests.py:59-100` |
| 双语目录各 55 篇 | 递归计数 `.md` | `docs/source_zh_cn`、`docs/source_en` |
| PR #653 的 checks 是 8 个条目 | checks 摘要：Quality Gate、pr_run_test、smoke、auto-label、docs × 4 | 抓取于 2026-11-15 |

## 五、踩过的坑

**第一，我以为"本地跑一遍覆盖率"能替代 `pr_run_test`。** 实际是子集的分母不是全仓，那三个阈值它证明不了。设计里的结论是这份输出永远只能是 `UNKNOWN`，附 `scope=subset`。想把它写成 `PASS` 的冲动来自"我明明跑过了"——但"跑过"和"证明了"不是一件事，而门禁要的是后者。

**第二，我以为"11 类检查"就是 11 个 CI check。** 实际 PR #653 的摘要里只有 8 个条目。11 类是判定类别，不是 check 个数；其中双语配对是这次确认的 DevFlow 策略，不是现有 CI 的全局硬门禁。这个区分不写清，读者会以为"11 类都改完就绿了"，然后被分支保护再拦一次。

**第三，我以为 auto-label 是模糊匹配。** 实际是 `prBody.includes('- [x] ' + type)`，连 `[x]` 的大小写都算数，写成 `- [X]` 不会命中。更麻烦的是模板与映射的文案漂移：`CI/CD（持续集成/持续部署）` 对 `CI/CD（流水线工程）`，`Dependency（依赖项更新）` 对 `Dependency（依赖更新）`。我把两边的行号都核对过，说明"勾选正确"和"拿到标签"之间还隔着一张映射表。

## 六、可复制清单

| 门禁 | 本地判定 | 可能的判定值 |
|---|---|---|
| 体量 | `git diff --numstat` 求和，排除二进制 | PASS / FAIL |
| 关联 Issue | 正文含 `Fixes #N`、`Closes #N` 或裸 `#N` | PASS / FAIL |
| UT 路径 | `git diff --name-only` 是否含 `tests/UT/` | PASS / FAIL / NA |
| DCO | `git log --format=%B` 每条含 `Signed-off-by:` | PASS / FAIL |
| 标题 | `[type][scope]<subject>`，type 取 8 个值 | PASS / FAIL |
| 标签串 | 正文 `- [x] <精确文案>` 是否在映射键里 | PASS / FAIL / UNKNOWN |
| 文档配对 | zh/en 同名路径双向存在 | PASS / FAIL / UNKNOWN |
| 覆盖率 | 子集可跑，全量交 CI | UNKNOWN |

```bash
base=$(git merge-base origin/master HEAD)
git diff --numstat "$base" | awk '$1 != "-" { s += $1 } END { print s }'
git log --format=%B "$base"..HEAD | grep -c '^Signed-off-by:'
git diff --name-only "$base" | grep -E '^tests/UT/' || echo 'no UT change'
```

`awk` 里的 `$1 != "-"` 是在排除二进制文件：二进制在 numstat 里的新增行数是 `-`，直接求和会算错。

`FAIL` 与 `UNKNOWN` 的分界只有一句：已知缺对侧变更就是 `FAIL`，映射不明或内容未复核就是 `UNKNOWN`。两者都阻止晋级，区别在于人要不要去补证据。

四条不变量，可以直接贴进任何 Agent 的规则文件：

1. 不许用 `PASS` 表示"没检查"；`UNKNOWN` 必须写原因。
2. 任何结论必须绑 head SHA；SHA 变了结论作废。
3. 远端写之前查幂等，写完之后回读；不确定就报 `blocked`，不要盲目重试。
4. 未验证项必须出现在最终报告的 `unverified` 字段里。

报告的最小字段集：`action`、当前状态、证据、`head_sha`、`blocker`、建议的下一个 action、需确认项、`unverified`。

最后一条操作性建议：读文件用 Python 并显式 `encoding="utf-8"`，别信终端。我在 PowerShell 里 `Get-Content` 一个 UTF-8 文件，满屏乱码，第一反应是"文件坏了"；换 Python 读，一切正常。设计文档里为此留了一句：shell 显示乱码不足以证明源文件损坏，不据此执行编码"修复"。

## 七、边界与未做的事

| 不做 | 理由 |
|---|---|
| 自动创建 Issue | 只产出 `issue-brief` 草稿，Issue Form 的字段约束另算 |
| 执行合入 | `merge` 只核验，接口不提供执行开关 |
| 顺手修标签文案 | 属仓库维护，只告警、不提交修复 PR |
| 代替人工 Review 下结论 | 与 #656、#660 的既有边界冲突 |
| NPU 或真机复现 | 无硬件，只承诺逻辑层可验证 |
| 全量本地跑 UT | 依赖含 torch，安装与运行成本过高 |
| 发明代码风格规范 | 仓库没有 `pyproject`、没有 `pre-commit`，判定不成立 |

现状要说清楚：设计文档是 Draft v0.2（2026-11-14），尚未实现，仓库里还没有 `.agents/skills/aisbench-devflow/`。承载它的 PR #669（`[docs][agents]`，+5009/−0）仍是 open。写这篇时我顺手看了它的 checks：`pr_run_test`、`skill_unit_tests`、`auto-label` 与 4 个 docs 构建通过，`PR Quality Gate` 是失败。失败的是哪一项，我没能从能读到的接口里取到证据——按本文自己的规矩，这一项只能记 `UNKNOWN`，不许猜。有点讽刺，但也正好：这套设计的第一条原则，先落在自己身上。

效果口径：本文没有效果数字，也不该有。设计里的表述是"目标是缩短可前移项的反馈回路"，并明确不承诺固定的"9 项全本地"或"三秒全部验证"。等实现出来，往返时间才有得测。

这套方法不覆盖什么：不判断代码写得对不对，只判断格式与证据齐不齐；不覆盖 fork PR 的权限差异（`pull_request_target` 下 fork 的 token 只读，写标签会 403）；不覆盖仓库在 workflow 之外另设的 status check；也不覆盖 ruleset 与分支保护的变体——那些只能读远端或者问人。

## 八、附录：事实与来源

工作区文件（本篇真正读过的）：

- `posts/00-写作规范.md`：8 段结构、字数、文风与红线。
- `aisbench-devflow-设计文档.md`：§1.1 现状事实、§1.2 痛点、§1.3 技能格局、§2 目标与非目标、§3 六条原则、§4 的 L1/L2 分层、§6.3 head SHA 绑定、§7 门禁矩阵与四值约定、§8.1 与 §8.3 脚本接口、§12.1 双语策略、§13.2 既有成本、§18.1 已确认决策。
- `msdevflow-aisbench-可行性调研.md`：§2.2 的 8 个 check、§2.4 技能格局、§3 可行性逐项判定。
- `发文选题清单_软件工程与AI提效_20261115.md`：S2 条目的选题与素材清单。

上游仓库文件（本地克隆 `research/aisbench`，`master @ 15ea235`，2026-11-12）：

- `.github/workflows/pr_quality_check.yml:9-13, 14-21, 154-237`
- `.github/workflows/run-ut-on-pr-py.yml:3-24, 41, 66-86`
- `.github/workflows/run_smoke_test_pr_and_daily.yml:1-24`
- `.github/workflows/auto_label_pr.yml:39-61`
- `.github/pull_request_template.md:4-13`
- `tests/pytest.ini:69`、`.coveragerc`、`tests/run_tests.py:59-100`
- `docs/source_zh_cn/develop_guide/contributing.md:246-306`
- `requirements/runtime.txt`

外部事实与实测（2026-11-15）：

- PR #653 checks 摘要：8 个条目，其中 `run_smoke_test_cases` 与 `pr_run_test` 在自托管 runner 上。
- PR #669 metadata 与 checks：open，`+5009 −0`，`PR Quality Gate` 为 failure。
- 递归计数：`docs/source_zh_cn` 与 `docs/source_en` 各 55 篇 `.md`；`tests/UT` 252 个 `.py`，其中 7 个匹配 `import torch`；`ais_bench/` 1099 个 `.py`。
- 计数方式：PowerShell 7 的 `Get-ChildItem -Recurse` 与 `Select-String`，按扩展名和字面串匹配，不做语义判断。
