# KasNet-Wallet-Skills

English | [简体中文](README.zh-CN.md)

Let your AI assistant check your Kaspa balance, wallet status, fees, and transactions with KasNetWallet on Windows, and sign the site's message when you issue a TuweIssue pro master. Sends and anchors spend KAS only after you name what to spend and agree.

The wallet program is [KasNetWallet](https://github.com/lifeme2027/KasNetWallet), tag `v0.12.1`.

The command is `KasNetWallet.Cli`. The keystore is `%APPDATA%\KasNetWallet`. The password comes only from the environment variable `KASNET_WALLET_PASSWORD`.

A TuweIssue pro issue uses this skill together with [Tuwe-Issue-Skills](https://github.com/lifeme2027/Tuwe-Issue-Skills). This skill returns the mainnet address, the signature of the exact site message, and, after the user agrees, an anchor transaction id. Issuing the master stays in `tuwe-issue`.

## Quick install

With the [skills CLI](https://www.skills.sh/docs) (needs Node.js):

```bash
npx skills add lifeme2027/KasNet-Wallet-Skills
```

As a Gemini CLI extension (the repository root has `gemini-extension.json`):

```bash
gemini extensions install https://github.com/lifeme2027/KasNet-Wallet-Skills
```

For other clients, copy or import the files listed under [Clients](#clients-that-read-skillmd) below.

## Example prompts

- `Check my Kaspa balance.`
- `查看我的 Kaspa 钱包状态和余额。`
- `Look up Kaspa transaction <txid> and tell me whether it is confirmed.`
- `Sign this TuweIssue pro login message with my wallet. Do not change the text.`

A read-only walkthrough (status, balance, transaction lookup, no spending) is in [skills/kasnet-wallet/references/kasnet-wallet-readonly-example.md](skills/kasnet-wallet/references/kasnet-wallet-readonly-example.md).

Each directory's `INSTALL.txt` gives the install path. The full list is in `PACKAGES.txt`.

Version 0.12.1.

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

## Security notes

- The wallet password comes only from the environment variable `KASNET_WALLET_PASSWORD` that is already set for the process. It is not put into a command argument, a repository, a log, or a reply.
- A private key or recovery phrase is never put into a command argument, a repository, a log, or a reply. When you create a wallet, the recovery phrase is shown once so you can back it up. When you import from a mnemonic file, the words are not repeated in the reply.
- The default network is mainnet, so balances and transfers there are real KAS.
- `send` runs only when you name the address and the amount. `anchor` sends about 0.21 KAS plus the fee to this wallet's own address and runs only after you name the content hash and agree to the spend. A fee warning is accepted only after you accept it.
- A signature of a TuweIssue message is given only to the call that asked for it. The signed text is the exact text returned by the site.
- This skill does not call https://base.tuwe.com and does not store the member token. Packing a `.kas` archive is `tuwezip`.
- If `KasNetWallet.Cli` is not on PATH, the skill builds it from https://github.com/lifeme2027/KasNetWallet at tag `v0.12.1`. Check that source before you build it.
- The skills.sh page for this skill shows third-party security audits. Read them before you install, and review the instructions in `SKILL.md` yourself.
