## cgflag

**北京航空航天大学** · 网络安全硕士在读 · 求职意向：网安 / AI 安全 / AI Infra 方向校招岗位

邮箱：[3438772254@qq.com](mailto:3438772254@qq.com)

关注 AI Agent 安全工程与沙箱基础设施。向 Tencent、TencentCloud、trpc-group 的 3 个开源仓库提交过 7 个 Pull Request，另有 4 个个人项目。本页每一项都附了可点开核对的依据，PR 状态按 GitHub 实际情况标注。

![上游开源仓库][stat-repo] ![Pull Request][stat-pr] ![个人项目][stat-own] ![带测试文件的 PR][stat-test]

### 技能与证据

- **Python** — VulnGym [#61](https://github.com/Tencent/VulnGym/pull/61) / [#81](https://github.com/Tencent/VulnGym/pull/81) 的定位修复、语义重建与校验脚本；CubeSandbox [#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) 权限模板示例；[VeriAgent-Lab](https://github.com/cgflag/VeriAgent-Lab) 等个人项目
- **Go** — trpc-agent-go [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) 的 `tool/` 模块；CubeSandbox 调度系列的 `CubeMaster` 与 `schedulerbench`
- **安全加固** — 防路径穿越与非法 commit 注入（[#81](https://github.com/Tencent/VulnGym/pull/81)）、shell 命令解析（[#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396)）、SSRF 防护（[#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) 系列）、双层 `tool-policy`（[#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219)）
- **虚拟化** — 4 台 8v16G nested-KVM 实机压测（[#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) 系列）
- **测试** — 7 个 PR 中 6 个带测试文件，含对抗用例与验收语料

常用技术：Python · Go · Docker · KVM · 安全审计 · AI Coding

### 开源贡献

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

#### 一、AI 白盒漏洞评测基准校准与校验器加固

[`Tencent/VulnGym`](https://github.com/Tencent/VulnGym) · PR [#61](https://github.com/Tencent/VulnGym/pull/61) · [#81](https://github.com/Tencent/VulnGym/pull/81) · ![Open / 审阅中][status-open]

- **目标**：让基准的定位结论不依赖模型猜测，让校验器经得起恶意输入。
- **#61 保守式漏洞定位修复**：禁止大模型猜测行号；拦截退化片段，并分离至人工复核集 `needs_human.csv`。
- **#81 样本语义修正与校验器加固**：修正 n8n RCE 样本的入口与关键操作语义标注；加固 `verify_nodes` / `run_verify_batch`，防路径穿越与非法 commit 注入。
- **实现**：`tools/` 下的 Python 脚本，#61 带 4 个测试文件。

#### 二、Agent 工具调用 Fail-Closed 安全护栏

[`trpc-group/trpc-agent-go`](https://github.com/trpc-group/trpc-agent-go) · PR [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) · ![独立方案设计与原型验证][status-proto]

- **目标**：在框架层给工具调用加一道默认拒绝的权限边界。
- **正交拦截**：以 `PermissionPolicy` 挂载到工具调用链路，与业务逻辑解耦。
- **统一解析**：复用 `internal/shellsafe`，避免重复实现带来的命令解析差异。
- **默认拒绝**：严格 Fail-Closed 策略，未显式允许的调用默认拒绝。
- **脱敏与审计**：Redact 密钥脱敏；有界异步 JSONL 审计，异步写入、缓冲有界。
- **实现**：`tool/` 模块 9 个 Go 源文件（`guard.go`、`policy.go`、`audit.go`、`redact.go` 等），14 个测试文件（含 `adversarial_test.go`、`acceptance_corpus_test.go`），附中英文档。

#### 三、AI 沙箱集群调度容错与双层权限控制

[`TencentCloud/CubeSandbox`](https://github.com/TencentCloud/CubeSandbox) · PR [#1666](https://github.com/TencentCloud/CubeSandbox/pull/1666) · [#1734](https://github.com/TencentCloud/CubeSandbox/pull/1734) · [#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) · [#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) · ![独立方案设计与实机验证][status-machine] ![独立方案设计][status-design]

- **目标**：让沙箱集群的调度在异常下可容错，并把工具权限收口到 Host 与 Guest 两层。
- **调度容错系列**（#1666 / #1734 / #1755）
  - CubeMaster 多策略调度 Profile
  - `schedulerbench` 离线仿真
  - Filter-before-Score 硬边界：先按硬性条件过滤，再对候选节点打分
  - 外部 HTTP 评分插件：带超时、熔断与 SSRF 防护
- **双层权限控制模板**（#1219）
  - Host + Guest 双层 `tool-policy` 权限控制
- **实现**：`CubeMaster` 与 `schedulerbench` 用 Go 编写，系列各 PR 带 12–14 个测试文件；#1219 为 Python 示例，带 `test_tool_allowlist.py`。
- **验证与结论**：在 4 台 8v16G nested-KVM 实机上压测，结果为 `VALID_NO_IMPROVEMENT`，按原样提交负结果报告。

### 个人项目

- **[VeriAgent-Lab](https://github.com/cgflag/VeriAgent-Lab)** `Python` — 长任务智能体的离线评测台：上下文压缩、`tree-sitter` 代码定位、vul / fix 双臂复放判定，以及 `SFT` / `RL` / `DPO` 训练数据清洗。
  - 上下文压缩：锁住可复用前缀，水位到达后批量归档旧观察
  - 代码定位：按语法树的函数边界取代码，而不是全文搜索
  - 双臂判定：候选要算数，必须漏洞版本崩溃、修复版本不崩，且两次复放一致；两次不一致记 `flaky`，环境问题不记到模型头上
  - CI 配置：`ruff check` + 离线 `pytest`
- **[TOW-IDS](https://github.com/cgflag/TOW-IDS)** `Python` — 论文复现：车载以太网入侵检测，基于三重叠小波变换，对比自定义 CNN、ResNet50 与 EfficientNetB0，附复现状态记录。
- **[rescue-prime-circom](https://github.com/cgflag/rescue-prime-circom-implemetation)** `Circom` — 信息安全竞赛项目：用 Circom 实现 Rescue-Prime 零知识友好哈希，含可复用电路模板、JS 参考实现与固定测试向量；实验性项目，未经审计。
- **[WPS-LaTeX2Equation-tool](https://github.com/cgflag/WPS-LaTex2Equation-tool)** `Python` — 工具：把 docx 里的 LaTeX 批量转成 WPS / Word 原生可编辑公式，直接改写 `document.xml`，不启动 Word、不调 COM。

### Pull Request 索引

| 仓库 | PR | 内容摘要 | 实现 | 状态 |
| --- | --- | --- | --- | --- |
| VulnGym | [#61](https://github.com/Tencent/VulnGym/pull/61) | 保守式漏洞定位修复：禁止猜测行号、拦截退化片段、分离人工复核集 `needs_human.csv` | Python，4 个测试文件 | ![Open / 审阅中][status-open] |
| VulnGym | [#81](https://github.com/Tencent/VulnGym/pull/81) | 修正 n8n RCE 样本入口与关键操作语义标注；加固 `verify_nodes` / `run_verify_batch`（路径穿越、非法 commit 注入） | Python | ![Open / 审阅中][status-open] |
| trpc-agent-go | [#2396](https://github.com/trpc-group/trpc-agent-go/pull/2396) | `PermissionPolicy` 正交拦截、复用 `internal/shellsafe`、Fail-Closed 默认拒绝、Redact 密钥脱敏、有界异步 JSONL 审计 | Go，14 个测试文件，中英文档 | ![独立方案设计与原型验证][status-proto] |
| CubeSandbox | [#1666](https://github.com/TencentCloud/CubeSandbox/pull/1666) / [#1734](https://github.com/TencentCloud/CubeSandbox/pull/1734) / [#1755](https://github.com/TencentCloud/CubeSandbox/pull/1755) | 多策略调度 Profile、`schedulerbench` 离线仿真、Filter-before-Score 硬边界、外部 HTTP 评分插件（超时 / 熔断 / SSRF 防护）、nested-KVM 实机压测与 `VALID_NO_IMPROVEMENT` 负结果报告 | Go，各 12–14 个测试文件 | ![独立方案设计与实机验证][status-machine] |
| CubeSandbox | [#1219](https://github.com/TencentCloud/CubeSandbox/pull/1219) | Host + Guest 双层 `tool-policy` 权限控制模板 | Python，1 个测试文件 | ![独立方案设计][status-design] |

<!-- 徽章定义：状态变化时只需改这里 -->

[stat-repo]: https://img.shields.io/badge/%E4%B8%8A%E6%B8%B8%E5%BC%80%E6%BA%90%E4%BB%93%E5%BA%93-3-1F6FEB?style=flat-square&labelColor=24292F
[stat-pr]: https://img.shields.io/badge/Pull%20Request-7-1F6FEB?style=flat-square&labelColor=24292F
[stat-own]: https://img.shields.io/badge/%E4%B8%AA%E4%BA%BA%E9%A1%B9%E7%9B%AE-4-1F6FEB?style=flat-square&labelColor=24292F
[stat-test]: https://img.shields.io/badge/%E5%B8%A6%E6%B5%8B%E8%AF%95%E6%96%87%E4%BB%B6%E7%9A%84%20PR-6-1F6FEB?style=flat-square&labelColor=24292F
[status-open]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-Open%20%2F%20%E5%AE%A1%E9%98%85%E4%B8%AD-2EA44F?style=flat-square&labelColor=24292F
[status-proto]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E7%8B%AC%E7%AB%8B%E6%96%B9%E6%A1%88%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%8E%9F%E5%9E%8B%E9%AA%8C%E8%AF%81-6E7781?style=flat-square&labelColor=24292F
[status-machine]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E7%8B%AC%E7%AB%8B%E6%96%B9%E6%A1%88%E8%AE%BE%E8%AE%A1%E4%B8%8E%E5%AE%9E%E6%9C%BA%E9%AA%8C%E8%AF%81-6E7781?style=flat-square&labelColor=24292F
[status-design]: https://img.shields.io/badge/%E7%8A%B6%E6%80%81-%E7%8B%AC%E7%AB%8B%E6%96%B9%E6%A1%88%E8%AE%BE%E8%AE%A1-6E7781?style=flat-square&labelColor=24292F
