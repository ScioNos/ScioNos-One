<p align="center"><img src="logo.svg" width="76" alt=""></p>
<h1 align="center">ScioNos One</h1>
<p align="center"><strong>Your AI. Your hardware. Your control.</strong></p>
<p align="center"><a href="README.md">Français</a> · <strong>English</strong> · <a href="HISTORY.en.md">History</a> · <a href="https://scionos.ch">ScioNos.ch</a></p>

**ScioNos One** is a desktop app for running AI models on your computer. Chat with a model, work on project files with an agent, and connect your development tools to the same local model.

Once you have downloaded a model, you can use it offline without an AI provider account. The interface is available in English and French.

## Downloads

| System | Download | Installation |
| --- | --- | --- |
| Windows x64 · RC3 | [EXE installer](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.3/ScioNos-One-1.0.0-rc.3-Windows-x64-setup.exe) | Run the installer and open ScioNos One from the Start menu. |
| Windows x64 · RC3 | [Portable ZIP](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.3/ScioNos-One-1.0.0-rc.3-Windows-x64.zip) | Extract the entire archive before opening `ScioNos One.exe`. |
| Linux x86-64 · RC2 | [AppImage](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage) | Make the file executable and open it. |
| macOS Apple Silicon · RC2 | [DMG disk image](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-macos-arm64.dmg) | Open the disk image and drag ScioNos One into Applications. |

**Windows RC3** · [Release notes](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0-rc.3) · [SHA-256 checksums](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.3/SHA256SUMS.txt) · [All releases](https://github.com/ScioNos/ScioNos-One/releases) · [Linux / macOS RC2 SHA-256](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/SHA256SUMS.txt)

**Before installing** — This release candidate is intended for testing. The Windows installer is unsigned and Apple has not notarized the macOS app. Your system may display a warning. Verify the download against its checksum before opening it.

- **Windows** requires WebView2. Both Windows downloads include the optional CUDA pack. On a compatible computer, install it under **Settings → Graphics**, then restart the engine.
- **Linux** uses WebKitGTK 4.1 for the native window. To start from a terminal, run these commands in your download folder.

```sh
chmod +x ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage
./ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage
```

## First steps

1. Open **Models**. Add a folder containing GGUF files or choose a model to download from Hugging Face. Models are distributed separately.
2. Open **Machine** to review available resources and performance estimates. Leave hardware selection on automatic for your first session.
3. Load the model and open **Conversations**. Try asking, “Turn these notes into meeting minutes. Separate decisions from open questions.”

## How can a model run when it is larger than available memory?

Some models, called *Mixture of Experts* (MoE) models, divide work among groups of parameters called experts. For each token the model generates, it uses only a subset of those experts.

ScioNos One can keep frequently used experts in memory and read others from an SSD on demand. This lets some models run even when the full file exceeds available memory. Performance depends on the model, conversation length, available memory and storage speed.

In **Machine**, you can compare estimates before changing settings and select which devices process the prompt and which generate the reply.

## Working with ScioNos One

| To… | Use… |
| --- | --- |
| Pick up a discussion across sessions | **Projects** and **Conversations** to organize chats and browse your history. |
| Compare GGUF models | **Models** to explore variants, file sizes and performance estimates. |
| Explore code or prepare a change | **Agents** to work with files and manage tool permissions. MCP servers can provide additional tools. |
| Use your model in Claude Code, Codex CLI or OpenCode | **Connections** to configure compatible applications to use the local server. |

## Local server and remote providers

**For applications connecting to your computer**, the local server supports three request formats.

| Protocol | Endpoint |
| --- | --- |
| OpenAI Chat Completions | `POST /v1/chat/completions` |
| OpenAI Responses | `POST /v1/responses` |
| Anthropic Messages | `POST /v1/messages` |

**To send a conversation to a remote service**, open **Providers** and choose RouterLab or add an OpenAI Chat Completions provider. Enter its base URL, model IDs and an API key if required.

> **Privacy** — When you use a local model, your computer processes the messages. Remote providers receive the messages you route to them. External tools may also contact their own services, depending on the permissions you grant.

## From ScioNos-C to ScioNos One

The project began on **28 November 2026** as ScioNos-C. Early Windows builds introduced Atelier, a workspace that gave conversations the full width of the window. In December, the beta added separate hardware selection for processing prompts and generating replies.

On **17 December 2026**, ScioNos-C became **ScioNos One**. The second release candidate brought Windows, Linux and macOS together in one release and introduced signature verification for future updates.

[Read the full history, from the first alpha to RC3 →](HISTORY.en.md)

## Updates

The automatic channel tracks stable releases only. Until the first stable release, the check under **Settings → About** may fail. To try another release candidate, download it from [GitHub Releases](https://github.com/ScioNos/ScioNos-One/releases).

## Report a problem

[Open an issue](https://github.com/ScioNos/ScioNos-One/issues/new) with your version, operating system, steps to reproduce and expected result. Remove API keys, private conversations and personal paths from screenshots or logs before posting.

This repository hosts ScioNos One downloads and documentation. GitHub’s automatic “Source code” archives contain the files in this distribution repository. Component licences are included with the app.
