## cgflag

**北京航空航天大学** · 网络安全硕士在读 · 求职意向：网安 / AI 安全 / AI Infra 方向实习 / 校招岗位

邮箱：[3438772254@qq.com](mailto:3438772254@qq.com) · 常用技术：Python / Go / Docker / KVM / 安全审计 / AI Coding

关注 **AI Agent 安全工程** 与 **沙箱基础设施**。向上游开源项目提 PR 之前，我先问自己三个问题：

- **可信** —— 评测的结论能信吗？（项目一）
- **可控** —— Agent 会乱用工具吗？（项目二）
- **可靠** —— 沙箱集群出事怎么办？（项目三）

7 个 PR、3 个上游仓库、4 个个人项目，每一项都附了可点开核对的链接。

![上游开源仓库][stat-repo] ![Pull Request][stat-pr] ![个人项目][stat-own] ![带测试文件的 PR][stat-test]

<details>
<summary>几个术语的人话版</summary>

- **Fail-Closed**：拿不准的时候，关门。白名单上没有的一律拒绝，连"名单读不出来"也按拒绝处理。
- **Filter-before-Score**：先按硬条件淘汰出局，再给剩下的打分，杜绝"高分的坏节点"。
- **Redact**：密钥、令牌这类敏感值先打码，再进日志。
- **nested-KVM**：虚拟机里再开虚拟机的两层虚拟化，用来实机压测沙箱集群。

</details>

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

### 项目一 · AI 白盒漏洞评测基准校准与校验器加固

[`Tencent/VulnGym`](https://github.com/Tencent/VulnGym) · PR [#61](https://github.com/Tencent/VulnGym/pull/61) · [#81](https://github.com/Tencent/VulnGym/pull/81) · ![Open / 审阅中][status-open]

> 评测基准像一场考试：**标准答案要是猜出来的、判卷程序要是能被糊弄，模型分数再高也不算数。**

我在这个基准上修的是两处：

- **#61 · 修"出答案"的方式** —— 禁止大模型猜测行号，定位只认有依据的；拦下退化片段，分离进人工复核集 `needs_human.csv`。**宁可少改，不可改错。**
- **#81 · 修"判卷程序"的防御** —— 先把题出对：修正 n8n RCE 样本的入口与关键操作语义标注；再把判卷守住：加固 `verify_nodes` / `run_verify_batch`，路径穿越与非法 commit 注入一律拦截。

```mermaid
flowchart TB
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
    G["校验器侧<br/>verify_nodes / run_verify_batch"] --> H{"输入检查"}
    H -- "路径穿越 / commit 注入" --> I["拦截"]
    H -- "未命中" --> J["放行 · 执行校验"]
  end
```

*图 1 ｜ 两个 PR 相互独立：Stage 1 收紧“答案怎么来”，Stage 2 同时修样本语义与校验器输入。图中目录名对应 PR 内实际路径。*

实现：`tools/` 下的 Python 脚本；#61 带 4 个测试文件，#81 含 45 个文件的样本与校验器改动。

### 项目二 · Agent 工具调用 Fail-Closed 安全护栏

[`trpc-group/trpc-agent-go`](https://github.com/trpc-group/trpc-agent-go) · PR [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) · ![独立方案设计与原型验证][status-proto]

> Agent 调用工具像新员工用权限：**白名单上没有的一律不放行**——这就是 Fail-Closed。

- **正交挂载** —— `PermissionPolicy` 作为独立关卡挂在工具调用链路上：业务代码不用知道它的存在，规矩却处处生效。
- **统一解析** —— 复用 `internal/shellsafe`：一处解析，处处同义，不给绕行留缝隙。
- **默认拒绝** —— 未显式允许的调用一律拒绝；出问题时选择关门，而不是放行。
- **留痕可查** —— 密钥先 Redact 脱敏，再写入有界异步 JSONL 审计：异步写不拖慢调用，缓冲有界不撑爆内存。

```mermaid
flowchart TB
  A["Agent 工具调用"] --> G["guard.go<br/>PermissionPolicy 挂载点"]
  G --> P{"白名单判定<br/>policy.go / rule.go"}
  P -- "未显式允许 / 策略不可用" --> X["默认拒绝 · Fail-Closed"]
  P -- "显式允许" --> S["internal/shellsafe<br/>统一命令解析"]
  S -- "解析失败" --> X
  S -- "解析通过" --> E["放行 · 工具执行"]
  X --> L["输出侧<br/>redact.go 密钥脱敏 + audit.go 有界异步 JSONL"]
  E --> L
```

*图 2 ｜ 判定路径与输出侧。guard / policy / rule / shellsafe / redact / audit 与 PR 内文件一一对应；放行与拒绝均入审计。*

实现：`tool/` 模块 9 个 Go 源文件（`guard.go`、`policy.go`、`audit.go`、`redact.go` 等），14 个测试文件——含对抗用例 `adversarial_test.go` 与验收语料 `acceptance_corpus_test.go`，附中英文档。

### 项目三 · AI 沙箱集群调度容错与双层权限控制

[`TencentCloud/CubeSandbox`](https://github.com/TencentCloud/CubeSandbox) · PR [#1666](https://github.com/TencentCloud/CubeSandbox/pull/1666) · [#1734](https://github.com/TencentCloud/CubeSandbox/pull/1734) · [#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) · [#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) · ![独立方案设计与实机验证][status-machine] ![独立方案设计][status-design]

> 集群调度像分诊：**先按硬条件出局，再谈择优**；沙箱里的工具权限是两道门——Host 与 Guest，**哪道说"不"都不通过**。

- **Filter-before-Score** —— 硬边界先行：不合格的节点直接出局，再对剩下的候选打分。
- **先仿真，后实机** —— CubeMaster 多策略调度 Profile 配 `schedulerbench` 离线仿真，先在离线环境验证，再上真实集群。
- **外部意见只当参考** —— 外部 HTTP 评分插件带超时、熔断、SSRF 防护：等太久就掐断，连挂就停用，地址必须过检查。
- **双层权限**（#1219）—— Host + Guest 两层 `tool-policy` 权限控制模板，门内还有门。
- **负结果也照写** —— 4 台 8v16G nested-KVM 实机压测未观察到改进，结论 `VALID_NO_IMPROVEMENT` 按原样写入报告。**实验是为了知道什么有效，不是为了证明我对。**

```mermaid
flowchart LR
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
```

*图 3 ｜ 调度改造与验证方法学对照：先离线仿真，后实机压测；结论为负时原样保留。*

```mermaid
flowchart TB
  A["沙箱内工具调用"] --> H{"Host 层 tool-policy"}
  H -- "允许" --> G{"Guest 层 tool-policy"}
  G -- "允许" --> E["沙箱内执行"]
  H -- "拒绝" --> X["拦截"]
  G -- "拒绝" --> X
```

*图 4 ｜ Host / Guest 双层 tool-policy：任一层拒绝即拦截。示例模板见 PR 1219 `examples/agent-tool-allowlist-sandbox/`。*

实现：`CubeMaster` 与 `schedulerbench` 用 Go 编写，系列各 PR 带 12–14 个测试文件；#1219 为 Python 示例模板，带 `test_tool_allowlist.py`。

### 个人项目

- **[VeriAgent-Lab](https://github.com/cgflag/VeriAgent-Lab)** `Python` — 长任务智能体的离线评测台：上下文压缩、`tree-sitter` 代码定位、vul / fix 双臂复放判定，以及 `SFT` / `RL` / `DPO` 训练数据清洗。
  - 上下文压缩：锁住可复用前缀，水位到达后批量归档旧观察
  - 代码定位：按语法树的函数边界取代码，而不是全文搜索
  - 双臂判定：候选要算数，必须漏洞版本崩溃、修复版本不崩，且两次复放一致；两次不一致记 `flaky`，环境问题不记到模型头上
  - CI 配置：`ruff check` + 离线 `pytest`
- **[TOW-IDS](https://github.com/cgflag/TOW-IDS)** `Python` — 论文复现：车载以太网入侵检测，基于三重叠小波变换，对比自定义 CNN、ResNet50 与 EfficientNetB0，附复现状态记录。
- **[rescue-prime-circom](https://github.com/cgflag/rescue-prime-circom-implemetation)** `Circom` — 信息安全竞赛项目：用 Circom 实现 Rescue-Prime 零知识友好哈希，含可复用电路模板、JS 参考实现与固定测试向量；实验性项目，未经审计。
- **[WPS-LaTeX2Equation-tool](https://github.com/cgflag/WPS-LaTex2Equation-tool)** `Python` — 工具：把 docx 里的 LaTeX 批量转成 WPS / Word 原生可编辑公式，直接改写 `document.xml`，不启动 Word、不调 COM。

### 技能与证据

- **Python** — VulnGym [#61](https://github.com/Tencent/VulnGym/pull/61) / [#81](https://github.com/Tencent/VulnGym/pull/81) 的定位修复、语义重建与校验脚本；CubeSandbox [#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) 权限模板示例；[VeriAgent-Lab](https://github.com/cgflag/VeriAgent-Lab) 等个人项目
- **Go** — trpc-agent-go [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) 的 `tool/` 模块；CubeSandbox 调度系列的 `CubeMaster` 与 `schedulerbench`
- **安全加固** — 防路径穿越与非法 commit 注入（[#81](https://github.com/Tencent/VulnGym/pull/81)）、shell 命令解析（[#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396)）、SSRF 防护（[#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) 系列）、双层 `tool-policy`（[#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219)）
- **虚拟化** — 4 台 8v16G nested-KVM 实机压测（[#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) 系列）
- **测试** — 7 个 PR 中 6 个带测试文件，含对抗用例与验收语料

### Pull Request 索引

| 仓库 | PR | 主题 | 状态 |
| --- | --- | --- | --- |
| VulnGym | [#61](https://github.com/Tencent/VulnGym/pull/61) | 保守式定位修复 · 禁止猜行号 · `needs_human.csv` | ![Open / 审阅中][status-open] |
| VulnGym | [#81](https://github.com/Tencent/VulnGym/pull/81) | n8n 样本语义修正 · 校验器加固（路径穿越 / commit 注入） | ![Open / 审阅中][status-open] |
| trpc-agent-go | [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) | Fail-Closed 护栏 · shellsafe 统一解析 · Redact · 有界审计 | ![独立方案设计与原型验证][status-proto] |
| CubeSandbox | [#1666](https://github.com/TencentCloud/CubeSandbox/pull/1666) / [#1734](https://github.com/TencentCloud/CubeSandbox/pull/1734) / [#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) | 调度 Profile · schedulerbench · Filter-before-Score · HTTP 评分插件 · 实机压测负结果 | ![独立方案设计与实机验证][status-machine] |
| CubeSandbox | [#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) | Host + Guest 双层 `tool-policy` 模板 | ![独立方案设计][status-design] |

<!-- 徽章定义：状态变化时只需改这里 -->

[stat-repo]: https://img.shields.io/badge/%E4%B8%8A%E6%B8%B8%E5%BC%80%E6%BA%90%E4%BB%93%E5%BA%93-3-1F6FEB?style=flat-square&labelColor=24292F
[stat-pr]: https://img.shields.io/badge/Pull%20Request-7-1F6FEB?style=flat-square&labelColor=24292F
[stat-own]: https://img.shields.io/badge/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE-4-1F6FEB?style=flat-square&labelColor=24292F
[stat-test]: https://img.shields.io/badge/%E5%B8%A6%E6%B5%8B%E8%AF%95%E6%96%87%E4%BB%B6%E7%9A%84%20PR-6-1F6FEB?style=flat-square&labelColor=24292F
[status-open]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-Open%20%2F%20%E5%AE%A1%E9%98%85%E4%B8%AD-2EA44F?style=flat-square&labelColor=24292F
[status-proto]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E7%8B%AC%E7%AB%8B%E6%96%B9%E6%A1%88%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%8E%9F%E5%9E%8B%E9%AA%8C%E8%AF%81-6E7781?style=flat-square&labelColor=24292F
[status-machine]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E7%8B%AC%E7%AB%8B%E6%96%B9%E6%A1%88%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E6%9C%BA%E9%AA%8C%E8%AF%81-6E7781?style=flat-square&labelColor=24292F
[status-design]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E7%8B%AC%E7%AB%8B%E6%96%B9%E6%A1%88%E8%AE%BE%E8%AE%A1-6E7781?style=flat-square&labelColor=24292F
