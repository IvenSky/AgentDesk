# AgentDesk for macOS

[中文说明](#中文说明) · [Downloads / 下载](https://github.com/IvenSky/AgentDesk/releases)

**One control center for multiple AI agents.** AgentDesk is a free, local macOS workspace for discovering and configuring different AI agent tools, coordinating serial and parallel workflows, scheduling tasks, reviewing execution logs, and tracking available usage and subscription information. Claude Code, Codex, Ollama and custom CLIs can be configured independently; the scheduler is not tied to a single model provider. Desktop-only tools can be managed and launched, but are not automatically dispatched without an execution interface. Use your existing accounts and model configurations; AgentDesk does not resell model access.

> **Early beta (v1.0.0-beta.1):** Tested on an Apple Silicon Mac. The distributed application is ad-hoc signed, not Developer ID signed or Apple notarized. macOS may reject launch. Do not disable Gatekeeper or other security protections. A notarized release is planned after beta validation.

## What works
- Discover installed Codex, Claude Code, Ollama, and supported desktop apps (installation/configuration required; availability does not prove login or model access).
- Execute serial hand-offs and independent parallel tasks, schedule once/daily/weekly, pause/resume, cancel, and read local execution logs.
- Read Codex account/usage windows when exposed by the CLI; read Claude Code authentication status when supported; list available Ollama models.
- Record subscription costs and renewal dates locally. No transactions or automatic billing modifications.

The core scheduler passed 20 isolated local acceptance checks on an Apple Silicon Mac. A synthetic Claude Code → Codex task was one example of a working two-agent serial hand-off, including a second run through the native window. The orchestration system also passed independent parallel and local custom-CLI tests. Codex response latency varied significantly; actual results depend on provider, CLI version and connectivity. Intel is included in the universal build but has not yet been tested on real Intel hardware. Gemini, all supported configurations, model invocation, and unattended production operations have not been exhaustively verified. This beta is for evaluation; it does not yet perform automatic PR approvals, usage-aware model routing or autonomous code merge.

## Installation
1. Download the ZIP from the selected prerelease's Assets. Check its SHA-256 against the release checksum.
2. Extract and move AgentDesk.app to Applications. Requires macOS 13+ (tested on Apple Silicon).
3. Verify installer provenance and code integrity before opening. Apple's security guidance: https://support.apple.com/en-us/102445. If the system refuses an unnotarized app, wait for a notarized release rather than weakening system protections.
4. Start AgentDesk and run its built-in self-check. First try a harmless local or synthetic task.

## Privacy and cost
AgentDesk stores settings and execution history locally and has a loopback-only interface. Its local state is not additionally encrypted. Selected CLI agents use their own provider credentials and permissions and may transmit prompts, consume existing usage quotas or incur charges. Serial hand-offs send preceding outputs to the next selected tool. Do not enter secrets or use sensitive repositories for initial evaluation. There is no advertising or analytics SDK in this beta. Core functionality is intended to stay free; future optional clearly labeled sponsorships will not depend on uploading code, prompts, account or quota data.

## Feedback
Open a GitHub Issue with macOS version, architecture, AgentDesk version, a short description, and reproducible steps. Do not attach secrets, private logs, account details, or project code.

This is a binary distribution repository. The app is not represented as an open-source release; third-party notices for Go and PureGo are included in the bundle. AgentDesk is independent of the providers listed above.

---

## 中文说明

**AgentDesk 是一个免费、本地运行的 macOS 多 Agent 统一调度工作台。**

统一发现和配置不同 Agent，将任务按顺序交接、并行派发或定时执行，集中记录运行结果和可用套餐信息。Claude Code、Codex、Ollama 及自定义 CLI 可以作为不同执行工具接入，不绑定单一模型服务商。仅有桌面界面的应用可以管理和打开，但没有执行接口时不能自动调度。

当前支持发现已安装的 Agent 工具，串行交接、并行调度、单次／每日／每周计划、暂停恢复及取消；记录本地运行结果；读取 Codex CLI 暴露的额度窗口和 Claude Code 登录状态；查询 Ollama 模型；手工记录订阅及续费日期。

**内测提醒：** v1.0.0-beta.1 只是早期测试版。Mac mini Apple Silicon 上已通过 20 项隔离验收及真实 Claude Code → Codex 虚构任务交接（作为一种调度示例）；尚未在真实 Intel Mac 上验证。Codex 延迟有波动，智谱套餐额度、真实账单自动同步及 PR 审查合并门禁尚未实现。此版本为 ad hoc 签名，未经 Apple 公证，系统可能阻止打开。请不要关闭 Gatekeeper；若受阻可等待正式公证版。

从 [Releases](https://github.com/IvenSky/AgentDesk/releases) 下载安装包，核对 SHA-256；解压至「应用程序」，先运行本机自检，再使用虚构数据测试。安装包内含第三方许可声明。

AgentDesk 不出售模型服务：各 CLI 依其自身登录和权限执行，可能联网、发送提示词并消耗套餐。串行交接会传递上一步输出。不要向测试任务输入密钥或敏感项目资料。本地状态未额外加密。本 beta 不含广告/分析 SDK；核心功能计划永久免费，未来探索可关闭、明确标识且不追踪私密数据的赞助位。

欢迎通过 Issues 反馈，不要附带账号信息、密钥、私人日志或源码。
