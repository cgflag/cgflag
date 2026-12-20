## cgflag

**北京航空航天大学** · 网络安全硕士在读 · 求职意向：网安 / AI 安全 / AI Infra 方向实习 / 校招岗位

邮箱：[3438772254@qq.com](mailto:3438772254@qq.com) · 主要技术：Python / Go / Docker / KVM / 安全审计 / AI Coding

关注 **AI Agent 安全工程** 与 **沙箱基础设施**。开源工作围绕一条主线展开：**为 Agent 的判定与执行建立可信边界**，按三个层次推进——

- **可信** · 评测层 —— 漏洞定位结论可核验（项目一）
- **可控** · 框架层 —— 工具调用受策略约束（项目二）
- **可靠** · 基础设施层 —— 集群调度具备容错能力（项目三）

7 个 Pull Request、3 个上游仓库、4 个个人项目，每项均附可核验链接。

![上游开源仓库][stat-repo] ![Pull Request][stat-pr] ![个人项目][stat-own]

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./overview-dark.svg">
  <img src="./overview.svg" alt="开源贡献全景：评测层、Agent 框架层、沙箱基础设施层，以及对应的上游仓库与 PR" width="800">
</picture>

> **状态标注约定**
>
> - `Open / 审阅中`：PR 已提交，等待上游评审，尚未合入。
> - `独立方案设计与原型验证` / `独立方案设计与实机验证` / `独立方案设计`：方案由本人独立完成并完成对应深度的验证，PR 已关闭、未合入上游。
>
> 以上标注均以链接的实际状态为准。

### 设计思维导图

自顶向下的设计分解：一条主线、三个层次、十一个关键设计、三条方法。读法自根向叶——先看层次，再看该层的关键设计，最后汇聚到方法主线。

```mermaid
mindmap
  root((为 Agent 的判定与执行<br/>建立可信边界))
    可信 · 评测层
      保守定位与人工复核分流
      校验器输入加固
    可控 · 框架层
      正交挂载 PermissionPolicy
      统一解析 internal/shellsafe
      Fail-Closed 默认拒绝
      有界异步审计
    可靠 · 基础设施层
      Filter-before-Score
      两段式验证
      外部评分故障隔离
      双层 tool-policy
      负结果归档
    方法主线
      判定依据可核验
      权限默认收敛
      结论如实归档
```

### 项目一 · AI 白盒漏洞评测基准校准与校验器加固

[`Tencent/VulnGym`](https://github.com/Tencent/VulnGym) · PR [#61](https://github.com/Tencent/VulnGym/pull/61) · [#81](https://github.com/Tencent/VulnGym/pull/81) · ![Open / 审阅中][status-open]

> **原则**：定位结论必须有据可依；校验器的可信度优先于模型的输出。

- **[#61](https://github.com/Tencent/VulnGym/pull/61) · 保守式漏洞定位** —— 禁止模型猜测行号，定位结论必须附带依据；退化片段经判定后分流至人工复核集 `needs_human.csv`，保证进入基准的每条定位均可追溯。
- **[#81](https://github.com/Tencent/VulnGym/pull/81) · 样本语义与校验器加固** —— 修正 n8n RCE 样本的入口与关键操作语义标注；为 `verify_nodes` / `run_verify_batch` 增加输入校验，覆盖路径穿越与非法 commit 注入两类攻击面。

```mermaid
flowchart TB
  classDef key fill:#1F6FEB,stroke:#1F6FEB,color:#FFFFFF
  classDef keep fill:#DAFBE1,stroke:#1A7F37,color:#04260F
  subgraph S1["Stage 1 · PR 61 · tools/fix_locations/"]
    direction LR
    A["输入<br/>既有定位标注"] --> B["保守修复约束<br/>禁止模型猜测行号"]
    B --> C{"退化片段判定"}
    C -- "通过" --> D["输出<br/>更新定位数据"]
    C -- "拦截" --> E["输出<br/>needs_human.csv 人工复核"]
  end
  subgraph S2["Stage 2 · PR 81 · tools/semantic_rebuild/"]
    direction LR
    F["样本侧<br/>n8n RCE 入口与关键操作语义修正"]
    G["校验器侧<br/>verify_nodes / run_verify_batch"] --> H{"输入检查<br/>路径穿越 / commit 注入"}
    H -- "命中" --> I["拦截"]
    H -- "未命中" --> J["放行 · 执行校验"]
  end
  class B,H key
  class E keep
```

*图 1 ｜ 两个 PR 相互独立：Stage 1 收紧定位依据，Stage 2 同时修正样本语义与校验器输入。蓝色为关键设计节点，绿色为复核分流出口，取舍见下表。*

**关键设计与取舍**

| 关键设计 | 现实考量 | 选型与取舍 |
| --- | --- | --- |
| 保守定位约束（#61） | 基准是公共品：一条错误定位会沿下游所有对比实验传播 | 精确率优先于召回率——放弃模型自由猜测行号的高覆盖，换取每条定位可追溯 |
| 退化片段分流（#61） | 自动定位的置信度存在边界，边界内样本静默丢弃即永久数据损失 | 将不确定性显式建模为人工复核队列 `needs_human.csv`，质量与样本利用率兼得 |
| 校验器输入校验（#81） | 校验器解析的样本本身是漏洞利用载体，恶意输入是常态而非例外 | 路径穿越与非法 commit 注入在数据进入系统的第一跳拦截，放弃"信任上游数据"的简化假设 |

实现：`tools/` 下的 Python 脚本，配套单元测试与回归样例。

### 项目二 · Agent 工具调用 Fail-Closed 安全护栏

[`trpc-group/trpc-agent-go`](https://github.com/trpc-group/trpc-agent-go) · PR [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) · ![独立方案设计与原型验证][status-proto]

> **原则**：工具调用的每次执行都经过统一的策略判定；判定语义遵循 Fail-Closed——策略未显式允许即拒绝。

- **正交挂载** —— `PermissionPolicy` 以中间件形式挂载于工具调用链路，策略判定与业务逻辑完全解耦。
- **统一解析** —— shell 命令解析收敛至 `internal/shellsafe`，判定语义全局一致，消除重复实现带来的解析分歧。
- **默认拒绝** —— 策略未显式允许、命令解析失败、策略加载异常三种情形下，判定结果均为拒绝。
- **脱敏与审计** —— 密钥经 Redact 脱敏后进入审计；审计写入采用有界异步 JSONL，调用路径保持低延迟，内存占用有明确上界。

```mermaid
flowchart TB
  classDef key fill:#1F6FEB,stroke:#1F6FEB,color:#FFFFFF
  classDef deny fill:#CF222E,stroke:#CF222E,color:#FFFFFF
  A["Agent 工具调用"] --> G["guard.go<br/>PermissionPolicy 挂载点"]
  G --> P{"白名单判定<br/>policy.go / rule.go"}
  P -- "未显式允许 / 策略不可用" --> X["默认拒绝 · Fail-Closed"]
  P -- "显式允许" --> S["internal/shellsafe<br/>统一命令解析"]
  S -- "解析失败" --> X
  S -- "解析通过" --> E["放行 · 工具执行"]
  X --> L["输出侧<br/>redact.go 密钥脱敏 + audit.go 有界异步 JSONL"]
  E --> L
  class P,S key
  class X deny
```

*图 2 ｜ 判定路径与输出侧。蓝色为关键设计节点，红色为 Fail-Closed 收敛点——三类异常路径全部汇入同一出口。取舍见下表。*

**关键设计与取舍**

| 关键设计 | 现实考量 | 选型与取舍 |
| --- | --- | --- |
| 正交挂载 | 上游工具数量持续增长，逐工具内嵌检查的维护成本线性上升，且依赖每个工具作者的安全判断 | 判定收敛为链路级中间件 `PermissionPolicy`：一次挂载全量覆盖，安全语义集中单点可审计 |
| 复用 shellsafe | 命令解析语义微妙（引号、转义、子命令、环境展开），重写必然引入分歧 | 复用 `internal/shellsafe`：两套解析器并存时，攻击者永远瞄准较松的那套 |
| Fail-Closed 默认拒绝 | 误拒与误放行代价不对称：前者损耗一次重试，后者意味着沙箱内任意命令执行 | 选择 Fail-Closed 而非 Fail-Open；误拒率经外置策略与双策略文档（`DUAL_POLICY.md`）调节，安全与可用由运营参数平衡，异常语义由 4 个专项测试固定 |
| 有界异步审计 | 审计写入位于调用热路径：同步写叠加 IO 延迟，无界队列在突发流量下积压为内存风险 | 异步落盘保延迟、固定缓冲保内存上界、`Dropped` 计数保可观测——让丢弃可测量，可信度高于"绝不丢弃"的假设 |

**决策思维链**（现实考量 → 设计响应 → 保证与补偿）

```mermaid
flowchart TB
  classDef cons fill:#FFF8C5,stroke:#9A6700,color:#1F2328
  classDef resp fill:#1F6FEB,stroke:#1F6FEB,color:#FFFFFF
  classDef guar fill:#DAFBE1,stroke:#1A7F37,color:#04260F
  subgraph L1["覆盖成本"]
    direction LR
    A0["现实考量<br/>工具数量持续增长<br/>逐工具检查成本线性上升"] --> R0["设计响应<br/>PermissionPolicy<br/>链路级中间件挂载"] --> G0["保证<br/>单点可审计<br/>业务侧零侵入"]
  end
  subgraph L2["代价不对称"]
    direction LR
    A1["现实考量<br/>误拒 = 一次重试<br/>误放行 = 任意命令执行"] --> R1["设计响应<br/>Fail-Closed 默认拒绝"] --> G1["保证<br/>误拒率经双策略调节<br/>语义由 4 个测试固定"]
  end
  subgraph L3["解析单点"]
    direction LR
    A2["现实考量<br/>解析语义微妙<br/>双解析器并存即双重攻击面"] --> R2["设计响应<br/>统一收敛 internal/shellsafe"] --> G2["保证<br/>判定语义全局一致"]
  end
  subgraph L4["热路径约束"]
    direction LR
    A3["现实考量<br/>同步审计叠加 IO 延迟<br/>无界队列积压为内存风险"] --> R3["设计响应<br/>有界异步 JSONL 审计"] --> G3["保证<br/>Dropped 计数<br/>让丢弃可测量"]
  end
  class A0,A1,A2,A3 cons
  class R0,R1,R2,R3 resp
  class G0,G1,G2,G3 guar
```

*图 5 ｜ 项目二决策思维链：琥珀色为现实考量，蓝色为设计响应，绿色为保证与补偿。与图 2 对照阅读——图 2 是运行时判定路径，图 5 是设计推理路径。*

实现：`tool/` 模块 9 个 Go 源文件（`guard.go`、`policy.go`、`audit.go`、`redact.go` 等），14 个测试文件——含对抗用例 `adversarial_test.go` 与验收语料 `acceptance_corpus_test.go`，附中英文档。

<details>
<summary>实现拆解 · 文件地图与阅读路径</summary>

**关键文件地图**（对应 PR [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) 的 `tool/` 目录，函数名均为 PR 内真实新增）

| 文件 | 角色 |
| --- | --- |
| `guard.go` | 挂载点：`NewGuard` / `WithPolicy` / `WithAuditor` / `CheckToolPermission` |
| `policy.go` | 策略来源：`DefaultPolicy`（内置默认拒绝）、`ParsePolicy` / `LoadPolicyFile`（外置策略文件） |
| `rule.go` | 可组合附加规则：`NamedRule`、`DenyToolNames` / `AskToolNames` / `DenyCommandSubstrings` |
| `scan.go` | 检测引擎：19 个 `scan*` 函数——shell 命令、密钥、路径、网络、死循环、资源滥用、git alias 注入 |
| `extract.go` / `compose.go` | 参数与代码块解析；`Compose` 取首个非放行结果（deny / ask 优先生效） |
| `redact.go` | 脱敏：`RedactText` / `RedactJSON` / `AfterToolRedact`（工具结果侧同样经过脱敏） |
| `audit.go` | 审计：`NewAsyncFileAuditor` + `Dropped` 计数（缓冲满则丢弃、`Close` 时刷盘）——"有界异步"的实现处 |

**Fail-Closed 语义由以下测试固定**：`TestFailClosed_UnparsableCommand`、`TestNullArguments_FailClosed`、`TestMalformedArguments_FailClosed`、`TestUnknownPolicyKey_Rejected`——命令解析失败、参数为空或畸形、策略含未知键，判定均为拒绝。性能预算同样纳入测试：`TestScanPerf_500CommandsUnderOneSecond`。

**阅读路径**：`tool/safety/README.md`（总体设计）→ `tool/safety/DUAL_POLICY.md`（双策略）→ `guard.go` → `policy.go` → `scan.go` → `audit.go`。

</details>

### 项目三 · AI 沙箱集群调度容错与双层权限控制

[`TencentCloud/CubeSandbox`](https://github.com/TencentCloud/CubeSandbox) · PR [#1666](https://github.com/TencentCloud/CubeSandbox/pull/1666) · [#1734](https://github.com/TencentCloud/CubeSandbox/pull/1734) · [#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) · [#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) · ![独立方案设计与实机验证][status-machine] ![独立方案设计][status-design]

> **原则**：调度先过滤后评分，硬约束优先于启发式；工具权限由 Host 与 Guest 两层策略独立裁决。

- **Filter-before-Score** —— 先按硬约束过滤候选节点，再对通过过滤的节点评分，硬性条件在启发式评分之前生效。
- **先仿真，后实机** —— CubeMaster 多策略调度 Profile 配套 `schedulerbench` 离线仿真，验证路径自离线环境延伸至真实集群。
- **外部评分的故障隔离** —— 外部 HTTP 评分插件内置超时、熔断与 SSRF 防护，评分服务异常时自动降级，调度主链路保持可用。
- **双层权限**（[#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219)）—— Host 与 Guest 两层 `tool-policy` 独立裁决，任一层拒绝即拦截；配套可直接运行的配置模板与测试。
- **负结果归档** —— 4 台 8v16G nested-KVM 实机压测未观察到改进，结论以 `VALID_NO_IMPROVEMENT` 原样归档，为后续优化保留真实基线。

```mermaid
flowchart LR
  classDef key fill:#1F6FEB,stroke:#1F6FEB,color:#FFFFFF
  classDef keep fill:#DAFBE1,stroke:#1A7F37,color:#04260F
  subgraph ARCH["运行时调度管线 · CubeMaster（Go）"]
    T["沙箱任务"] --> F["Filter · 硬边界过滤"]
    F --> C["Score · 多策略 Profile"]
    C --> E["外部 HTTP 评分插件<br/>超时 / 熔断 / SSRF 防护"]
    E --> N["节点选定"]
  end
  subgraph EVAL["验证方法学 · PR 1666 / 1734 / 1755"]
    V1["schedulerbench<br/>离线仿真"] --> V2["4 台 8v16G nested-KVM<br/>实机压测"] --> V3["结论 VALID_NO_IMPROVEMENT<br/>负结果 · 如实上报"]
  end
  EVAL -. "评估同一套调度逻辑" .-> ARCH
  class F,V2 key
  class V3 keep
```

*图 3 ｜ 调度改造与验证方法学对照：先离线仿真，后实机压测；结论为负时原样归档。蓝色为关键设计节点，绿色为负结果出口，取舍见下表。*

**关键设计与取舍**

| 关键设计 | 现实考量 | 选型与取舍 |
| --- | --- | --- |
| Filter-before-Score | 可行性判定与优劣排序混在同一评分函数内，权重调参同时服务两个目标，硬约束随调参漂移 | 两阶段解耦：硬约束先行划定可行域，评分只在可行域内排序，各自独立演进 |
| 两段式验证路径 | 仿真可重复但存在环境差距（缓存 / IO / 网络抖动），实机真实但昂贵且难以复现 | `schedulerbench` 大规模筛策略，4 台 nested-KVM 实机验真值：仿真负责广度，实机负责深度 |
| 外部评分故障隔离 | 外部依赖必然故障：网络超时、连环失败，配置的 URL 也可能被诱导指向内网（SSRF） | 超时快速失败、熔断阻断雪崩、SSRF 校验管住配置面，故障被限制在评分插件内部 |
| 双层 tool-policy（#1219） | Host 与 Guest 分属两个信任域：平台运营者与 Agent 使用者的权限决策压入单层会互相覆盖 | 两层独立裁决、拒绝统一收敛；以模板交付（配置 + 测试），使用者按需实例化 |
| 负结果归档 | 提交 PR 的常见动机是被合入，负结果往往被静默丢弃 | `VALID_NO_IMPROVEMENT` 如实归档：负结果是实验产出，为社区省去重复试错，为后续优化保留基线 |

```mermaid
flowchart TB
  classDef key fill:#1F6FEB,stroke:#1F6FEB,color:#FFFFFF
  classDef deny fill:#CF222E,stroke:#CF222E,color:#FFFFFF
  A["沙箱内工具调用"] --> H{"Host 层 tool-policy"}
  H -- "允许" --> G{"Guest 层 tool-policy"}
  G -- "允许" --> E["沙箱内执行"]
  H -- "拒绝" --> X["拦截"]
  G -- "拒绝" --> X
  class H,G key
  class X deny
```

*图 4 ｜ Host / Guest 双层 tool-policy：两层独立裁决，拒绝统一收敛至拦截出口。示例模板见 PR 1219 `examples/agent-tool-allowlist-sandbox/`。取舍：Host 与 Guest 分属两个信任域，双层裁决的复杂度换取两域权限各自收口。*

**决策思维链**（现实考量 → 设计响应 → 保证与补偿）

```mermaid
flowchart TB
  classDef cons fill:#FFF8C5,stroke:#9A6700,color:#1F2328
  classDef resp fill:#1F6FEB,stroke:#1F6FEB,color:#FFFFFF
  classDef guar fill:#DAFBE1,stroke:#1A7F37,color:#04260F
  subgraph L1["职责分离"]
    direction LR
    A1["现实考量<br/>可行性与优劣混在评分函数内<br/>硬约束随调参漂移"] --> R1["设计响应<br/>Filter-before-Score<br/>两阶段解耦"] --> G1["保证<br/>可行域确定<br/>评分独立演进"]
  end
  subgraph L2["验证分工"]
    direction LR
    A2["现实考量<br/>仿真与实机存在环境差距<br/>实机昂贵且难以复现"] --> R2["设计响应<br/>schedulerbench + nested-KVM<br/>两段式验证"] --> G2["保证<br/>仿真负责广度<br/>实机负责深度"]
  end
  subgraph L3["故障边界"]
    direction LR
    A3["现实考量<br/>外部依赖必然故障<br/>配置面同样存在 SSRF 暴露"] --> R3["设计响应<br/>超时 / 熔断 / SSRF 校验"] --> G3["保证<br/>故障限制在评分插件内<br/>主链路保持可用"]
  end
  subgraph L4["信任域"]
    direction LR
    A4["现实考量<br/>Host 与 Guest 分属两个信任域<br/>单层策略互相覆盖"] --> R4["设计响应<br/>双层 tool-policy<br/>独立裁决"] --> G4["保证<br/>两域权限各自收口<br/>模板化交付"]
  end
  subgraph L5["归档纪律"]
    direction LR
    A5["现实考量<br/>负结果常被静默丢弃<br/>验证体系随之失去公信力"] --> R5["设计响应<br/>VALID_NO_IMPROVEMENT<br/>负结果归档"] --> G5["保证<br/>社区省去重复试错<br/>后续优化保留基线"]
  end
  class A1,A2,A3,A4,A5 cons
  class R1,R2,R3,R4,R5 resp
  class G1,G2,G3,G4,G5 guar
```

*图 6 ｜ 项目三决策思维链：五条推理路径与图 3 的运行时管线一一对应——调度管线里每个环节，都由一条现实考量驱动。*

实现：`CubeMaster` 与 `schedulerbench` 以 Go 实现，系列各 PR 均包含 12–14 个测试文件；#1219 提供完整的 Python 配置模板。

<details>
<summary>实现拆解 · 文档地图与阅读路径</summary>

**调度系列（[#1666](https://github.com/TencentCloud/CubeSandbox/pull/1666) / [#1734](https://github.com/TencentCloud/CubeSandbox/pull/1734) / [#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755)）文档地图**（路径均可在 PR 内查到）

| 路径 | 内容 |
| --- | --- |
| `docs/guide/cubemaster-scheduler-config.md` | 用户视角：调度 Profile 配置方法 |
| `docs/dev/scheduler-profile-config-example.md` | 配置示例详解 |
| `docs/dev/scheduler-simulator-benchmark.md` | `schedulerbench` 离线仿真设计 |
| `docs/dev/scheduler-metrics.md` | 指标体系 |
| `docs/dev/scheduler-benchmark-report-schema.md` | 基准报告 schema |
| `docs/dev/topic1-enhancement-ablation-20260914/` | 消融实验记录 |
| `docs/dev/topic1-live-supplement-20260914/` | 实机补充实验（`small-experiments/RESULTS.md` 为结论） |
| `CubeMaster/examples/external-http-score/` | HTTP 评分插件示例（含 `VERIFY.md` 验证记录） |

**[#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) 模板本体**：`examples/agent-tool-allowlist-sandbox/`（配置模板 + `test_tool_allowlist.py`）。

**阅读路径**：先 `docs/guide/`（掌握配置）→ 再 `docs/dev/scheduler-*`（理解设计）→ 最后 `topic1-*`（实验证据链与 `VALID_NO_IMPROVEMENT` 结论的形成过程）。

</details>

### 方法主线

三个项目与个人项目共享同一套工作方法——

| 方法 | 落点 |
| --- | --- |
| **判定依据可核验** | VulnGym 保守定位（[#61](https://github.com/Tencent/VulnGym/pull/61)）与 [VeriAgent-Lab](https://github.com/cgflag/VeriAgent-Lab) 双臂复放判定：结论均由确定性证据支撑 |
| **权限默认收敛** | trpc-agent-go Fail-Closed 护栏（[#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396)）与 CubeSandbox 双层 `tool-policy`（[#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219)）：同一策略思想在框架层与基础设施层分别落地 |
| **结论如实归档** | CubeSandbox `VALID_NO_IMPROVEMENT` 负结果报告与 [TOW-IDS](https://github.com/cgflag/TOW-IDS) 复现状态记录：结果以事实为准，正负均存档 |

### 个人项目

- **[VeriAgent-Lab](https://github.com/cgflag/VeriAgent-Lab)** `Python` — 长任务智能体的离线评测台：上下文压缩、`tree-sitter` 代码定位、vul / fix 双臂复放判定，以及 `SFT` / `RL` / `DPO` 训练数据清洗。
  - 上下文压缩：可复用前缀锁定 + 水位触发的批量归档，兼顾缓存命中与关键事实保留
  - 代码定位：基于语法树按函数边界提取上下文，替代全文检索
  - 双臂复放判定：漏洞版本崩溃、修复版本通过、两次复放一致方可采信；不一致样本标记 `flaky` 并隔离
- **[TOW-IDS](https://github.com/cgflag/TOW-IDS)** `Python` — 论文复现：车载以太网入侵检测（三重叠小波变换），实现完整训练管线并对比自定义 CNN、ResNet50、EfficientNetB0，附复现状态记录。
- **[rescue-prime-circom](https://github.com/cgflag/rescue-prime-circom-implemetation)** `Circom` — 信息安全竞赛项目：以 Circom 实现 Rescue-Prime 零知识友好哈希，提供可复用电路模板、JS 参考实现与固定测试向量；实验性质，尚未经第三方审计。
- **[WPS-LaTeX2Equation-tool](https://github.com/cgflag/WPS-LaTex2Equation-tool)** `Python` — 将 docx 中的 LaTeX 文本批量转换为 WPS / Word 原生公式（LaTeX → MathML → OMML），纯文档内处理，无外部进程依赖。

### 技能与证据

- **Python** — VulnGym [#61](https://github.com/Tencent/VulnGym/pull/61) / [#81](https://github.com/Tencent/VulnGym/pull/81) 的定位修复、语义重建与校验脚本；CubeSandbox [#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) 权限模板；[VeriAgent-Lab](https://github.com/cgflag/VeriAgent-Lab) 等个人项目
- **Go** — trpc-agent-go [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) 的 `tool/` 模块；CubeSandbox 调度系列的 `CubeMaster` 与 `schedulerbench`
- **安全加固** — 路径穿越与 commit 注入防御（[#81](https://github.com/Tencent/VulnGym/pull/81)）、shell 命令解析与策略判定（[#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396)）、SSRF 防护与故障隔离（[#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) 系列）、双层 `tool-policy`（[#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219)）
- **虚拟化** — 4 台 8v16G nested-KVM 实机压测（[#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) 系列）
- **测试工程** — 判定路径由对抗用例、验收语料与性能预算测试覆盖（[#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) 等）

### Pull Request 索引

| 仓库 | PR | 主题 | 状态 |
| --- | --- | --- | --- |
| VulnGym | [#61](https://github.com/Tencent/VulnGym/pull/61) | 保守定位修复 · 人工复核分流 `needs_human.csv` | ![Open / 审阅中][status-open] |
| VulnGym | [#81](https://github.com/Tencent/VulnGym/pull/81) | n8n 样本语义修正 · 校验器输入加固（路径穿越 / commit 注入） | ![Open / 审阅中][status-open] |
| trpc-agent-go | [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) | Fail-Closed 护栏 · shellsafe 统一解析 · Redact · 有界审计 | ![独立方案设计与原型验证][status-proto] |
| CubeSandbox | [#1666](https://github.com/TencentCloud/CubeSandbox/pull/1666) / [#1734](https://github.com/TencentCloud/CubeSandbox/pull/1734) / [#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) | 调度 Profile · schedulerbench · Filter-before-Score · HTTP 评分插件 · 实机压测负结果 | ![独立方案设计与实机验证][status-machine] |
| CubeSandbox | [#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) | Host + Guest 双层 `tool-policy` 模板 | ![独立方案设计][status-design] |

<!-- 徽章定义：状态变化时只需改这里 -->

[stat-repo]: https://img.shields.io/badge/%E4%B8%8A%E6%B8%B8%E5%BC%80%E6%BA%90%E4%BB%93%E5%BA%93-3-1F6FEB?style=flat-square&labelColor=24292F
[stat-pr]: https://img.shields.io/badge/Pull%20Request-7-1F6FEB?style=flat-square&labelColor=24292F
[stat-own]: https://img.shields.io/badge/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE-4-1F6FEB?style=flat-square&labelColor=24292F
[status-open]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-Open%20%2F%20%E5%AE%A1%E9%98%85%E4%B8%AD-2EA44F?style=flat-square&labelColor=24292F
[status-proto]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E7%8B%AC%E7%AB%8B%E6%96%B9%E6%A1%88%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%8E%9F%E5%9E%8B%E9%AA%8C%E8%AF%81-6E7781?style=flat-square&labelColor=24292F
[status-machine]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E7%8B%AC%E7%AB%8B%E6%96%B9%E6%A1%88%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E6%9C%BA%E9%AA%8C%E8%AF%81-6E7781?style=flat-square&labelColor=24292F
[status-design]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E7%8B%AC%E7%AB%8B%E6%96%B9%E6%A1%88%E8%AE%BE%E8%AE%A1-6E7781?style=flat-square&labelColor=24292F
