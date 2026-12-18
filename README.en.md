<p align="center"><img src="logo.svg" width="76" alt=""></p>
<h1 align="center">ScioNos One</h1>
<p align="center"><a href="README.md">Français</a> · <strong>English</strong> · Published by <a href="https://scionos.ch">ScioNos</a></p>

ScioNos One lets you chat with AI models on your computer, organize conversations into projects and work with agents. The interface is available in English and French.

You can use a local model without a provider account. If you select a remote provider, messages in that conversation are sent to its API.

## Download release candidate 1.0.0-rc.2

| System | Download | Installation |
| --- | --- | --- |
| Windows x64 | [EXE installer](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-Windows-x64-setup.exe) | Run the installer and open ScioNos One from the Start menu. |
| Windows x64 | [Portable ZIP](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-Windows-x64.zip) | Extract the entire archive before opening `ScioNos One.exe`. |
| Linux x86-64 | [AppImage](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage) | Make the file executable and open it. |
| macOS Apple Silicon | [DMG disk image](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-macos-arm64.dmg) | Open the disk image and drag ScioNos One into Applications. |

[Release notes](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0-rc.2) · [SHA-256 checksums](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/SHA256SUMS.txt) · [All releases](https://github.com/ScioNos/ScioNos-One/releases)

**Before installing** — This release candidate is intended for testing. The Windows installer is unsigned and Apple has not notarized the macOS app. Your system may display a warning. Verify the download against its checksum before opening it.

- **Windows** requires WebView2. Both Windows downloads include the optional CUDA pack. On a compatible computer, install it under **Settings → Graphics**, then restart the engine.
- **Linux** uses WebKitGTK 4.1 for the native window. To start from a terminal, run these commands in your download folder.

```sh
chmod +x ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage
./ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage
```

## Start your first conversation

1. In **Models**, download a model that fits your available memory or add the folder containing your GGUF files.
2. Load the model and start a conversation.
3. For a remote service, open **Providers** and choose RouterLab or add an API compatible with OpenAI Chat Completions.

Models are distributed separately. Each download includes the applicable component licences.

## Updates

The automatic channel tracks stable releases only. Until the first stable release, the check under **Settings → About** may fail. To try another release candidate, download it from [GitHub Releases](https://github.com/ScioNos/ScioNos-One/releases).
