# KasNet-Wallet-Skills

[English](README.md) | 简体中文

让 AI 助手在 Windows 上用 KasNetWallet 查看你的 Kaspa 余额、钱包状态、手续费和交易；签发 TuweIssue 专业版母版时，由它签署站点给出的消息。转账和锚定只有在你点名要花费的内容并同意之后才会花 KAS。

钱包程序是 [KasNetWallet](https://github.com/lifeme2027/KasNetWallet)，标签 `v0.12.1`。

命令是 `KasNetWallet.Cli`。密钥库在 `%APPDATA%\KasNetWallet`。密码只来自环境变量 `KASNET_WALLET_PASSWORD`。

TuweIssue 专业版签发会把这个 skill 和 [Tuwe-Issue-Skills](https://github.com/lifeme2027/Tuwe-Issue-Skills) 一起使用。这个 skill 返回主网地址、对站点原文消息的签名，以及在用户同意后的锚定交易号。签发母版仍由 `tuwe-issue` 完成。

## 快速安装

用 [skills CLI](https://www.skills.sh/docs)（需要 Node.js）：

```bash
npx skills add lifeme2027/KasNet-Wallet-Skills
```

作为 Gemini CLI 扩展安装（仓库根目录有 `gemini-extension.json`）：

```bash
gemini extensions install https://github.com/lifeme2027/KasNet-Wallet-Skills
```

其他客户端请按下面[客户端](#读取-skillmd-的客户端)列表复制或导入对应文件。

## 示例提问

- `查看我的 Kaspa 钱包状态和余额。`
- `Check my Kaspa balance.`
- `查询 Kaspa 交易 <txid>，告诉我是否已确认。`
- `用我的钱包签署这条 TuweIssue 专业版登录消息，不要改动文字。`

一份只读演示（状态、余额、交易查询，不花费）在 [skills/kasnet-wallet/references/kasnet-wallet-readonly-example.md](skills/kasnet-wallet/references/kasnet-wallet-readonly-example.md)。

每个目录的 `INSTALL.txt` 写明安装路径。完整列表在 `PACKAGES.txt`。

版本 0.12.1。

## 读取 SKILL.md 的客户端

把对应目录里的 `kasnet-wallet` 文件夹复制到该客户端的 skills 目录：

- grok
- claude
- cursor
- codex
- gemini-cli
- github-copilot
- chatgpt
- opencode

## 本地应用与其他客户端

| 目录 | 要导入的文件 |
| --- | --- |
| lmstudio | `kasnet-wallet.preset.json` |
| ollama | `Modelfile` |
| jan | `assistant.json` |
| open-webui | `kasnet-wallet.skill` |
| gpt4all | `system-prompt.txt` |
| anythingllm | `system-prompt.md` |
| cherry-studio | `system-prompt.md`，以及 `kasnet-wallet` 文件夹 |
| continue | `kasnet-wallet.md` |
| cline | `kasnet-wallet.md` |
| roo-code | `kasnet-wallet.md` |
| windsurf | `kasnet-wallet.md`，以及 `kasnet-wallet` 文件夹 |
| lobe-chat | `agent.json` |
| chatbox | `system-prompt.txt` |
| gemini-gem | `instructions.md` |

Ollama `Modelfile` 的第一行是 `replace-with-local-model`。创建模型前，把它换成本机已安装的模型。

## 安全说明

- 钱包密码只来自进程中已设置的环境变量 `KASNET_WALLET_PASSWORD`，不会放进命令参数、仓库、日志或回复。
- 私钥或助记词不会放进命令参数、仓库、日志或回复。创建钱包时，助记词只显示一次，供你备份。从助记词文件导入时，回复里不会重复这些词。
- 默认网络是主网，主网上的余额和转账都是真实的 KAS。
- `send` 只在你点名地址和金额时运行。`anchor` 会向本钱包自己的地址发送约 0.21 KAS 加手续费，只在你点名内容哈希并同意花费后运行。手续费警告只在你接受后才接受。
- TuweIssue 消息的签名只交给请求它的那次调用。签署的文字是站点返回的原文。
- 这个 skill 不调用 https://base.tuwe.com，也不保存会员令牌。打包 `.kas` 压缩包是 `tuwezip` 的事。
- 如果 PATH 上没有 `KasNetWallet.Cli`，skill 会从 https://github.com/lifeme2027/KasNetWallet 的 `v0.12.1` 标签构建。构建前请先检查这份源码。
- skills.sh 上这个 skill 的页面显示了第三方安全审计结果。安装前请阅读，并自己查看 `SKILL.md` 里的说明。
