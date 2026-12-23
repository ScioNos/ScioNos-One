[← Overview](README.en.md) · [Français](HISTORIQUE.fr.md)

# From ScioNos-C to ScioNos One

ScioNos-C began on 28 November 2026 with a focus on running local models on Windows. December brought the Atelier workspace, hardware selection and desktop packages for three operating systems.

Alpha and beta dates come from the development changelog. Build and publication dates are identified separately.

## 4 December 2026 · 0.1.0-alpha.1 — First portable build

ScioNos-C brought navigation and conversation history into one sidebar. Users could search conversations, identify the active model and switch between French and English. The Windows portable packaging work was recorded on 5 December.

## 7 December · 0.2.0-alpha.1 — Atelier

The home screen brought together recent conversations, the current model and measured response speed when available. An on-demand history drawer and a Ctrl+K command palette left more space for conversations.

## 7 December · 0.3.0-alpha.1 — Automatic settings

This milestone fixed how automatic planning used saved device measurements and configured MTP speculative generation. It also prevented incompatible trials from running together on first load while retaining the Atelier interface.

## 9 December · 0.4.0-alpha.1 — Early Mac builds

Multi-GPU planning accounted for the extra memory needed for speculative generation. Home screen suggestions opened as editable drafts. GitHub Actions produced a Metal build for Apple Silicon Macs.

## 11 December · 0.5.0-beta.1 — Hardware selection

The first beta let users choose separate devices for reading prompts and generating replies, with automatic selection still available. GitHub Actions produced the macOS build on 14 December. The beta announcement offered downloads for Windows x64 and Apple Silicon Macs.

## 14–17 December · 1.0.0-rc.1 — A redesigned interface

The RC1 branch was created on 14 December. On 17 December, the new bilingual interface brought together projects, conversations, the model library and agent connections. The first release candidate was announced for Windows x64 only.

## 17 December · 1.0.0-rc.2 — ScioNos-C becomes ScioNos One

ScioNos One launched on GitHub with an installer and portable ZIP for Windows x64, an AppImage for Linux x86-64 and a DMG for Apple Silicon Macs.

Graphics settings and application information now have separate tabs. A hardware wizard guides device selection, and the French interface includes 109 translated parameter descriptions. The update channel verifies signed manifests for future stable versions and checks downloaded files. Users decide when to run the installer.

[View the public release candidate and downloads](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0-rc.2)

## 23 December 2026 · 1.0.0-rc.3 — Windows x64

BigMoeOnEdge 0.58.0 adds NemoChonk support, LoRA controls and improved memory planning. Both Windows downloads include CPU, Vulkan and an optional offline CUDA 13.3 pack. Linux and macOS downloads remain on RC2.

[ScioNos One 1.0.0-rc.3](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0-rc.3)
