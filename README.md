# KasNet-Wallet-Skills

Skill packages for KasNetWallet 0.1.11-alpha on Windows. The wallet program is [KasNetWallet](https://github.com/lifeme2027/KasNetWallet), tag `v0.1.11-alpha`.

The command is `KasNetWallet.Cli`. The keystore is `%APPDATA%\KasNetWallet`. The password comes only from the environment variable `KASNET_WALLET_PASSWORD`.

A TuweIssue pro issue uses this skill together with [Tuwe-Issue-Skills](https://github.com/lifeme2027/Tuwe-Issue-Skills). This skill returns the mainnet address, the signature of the exact site message, and, after the user agrees, an anchor transaction id. Issuing the master stays in `tuwe-issue`.

Each directory's `INSTALL.txt` gives the install path. The full list is in `PACKAGES.txt`.

Version 0.1.11-alpha.

## Clients that read SKILL.md

Copy the `kasnet-wallet` folder from the matching directory into that client's skills directory:

- grok
- claude
- cursor
- codex
- gemini-cli
- github-copilot
- chatgpt
- opencode

## Local apps and other clients

| Directory | File to import |
| --- | --- |
| lmstudio | `kasnet-wallet.preset.json` |
| ollama | `Modelfile` |
| jan | `assistant.json` |
| open-webui | `kasnet-wallet.skill` |
| gpt4all | `system-prompt.txt` |
| anythingllm | `system-prompt.md` |
| cherry-studio | `system-prompt.md`, plus the `kasnet-wallet` folder |
| continue | `kasnet-wallet.md` |
| cline | `kasnet-wallet.md` |
| roo-code | `kasnet-wallet.md` |
| windsurf | `kasnet-wallet.md`, plus the `kasnet-wallet` folder |
| lobe-chat | `agent.json` |
| chatbox | `system-prompt.txt` |
| gemini-gem | `instructions.md` |

The first line of the Ollama `Modelfile` is `replace-with-local-model`. Replace it with a model already installed on this machine before you create the model.
