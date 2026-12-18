<p align="center"><img src="logo.svg" width="76" alt=""></p>
<h1 align="center">ScioNos One</h1>
<p align="center"><strong>Français</strong> · <a href="README.en.md">English</a> · Publié par <a href="https://scionos.ch">ScioNos</a></p>

ScioNos One permet de discuter avec des modèles d’IA sur votre ordinateur, d’organiser vos conversations en projets et de travailler avec des agents. L’interface est disponible en français et en anglais.

Vous pouvez utiliser un modèle local sans compte fournisseur. Si vous choisissez un fournisseur distant, les messages de cette conversation sont envoyés à son API.

## Télécharger la préversion 1.0.0-rc.2

| Système | Téléchargement | Installation |
| --- | --- | --- |
| Windows x64 | [Installateur EXE](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-Windows-x64-setup.exe) | Lancez l’installateur, puis ouvrez ScioNos One depuis le menu Démarrer. |
| Windows x64 | [Archive portable ZIP](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-Windows-x64.zip) | Extrayez tout le dossier avant de lancer `ScioNos One.exe`. |
| Linux x86-64 | [AppImage](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage) | Rendez le fichier exécutable, puis ouvrez-le. |
| macOS Apple Silicon | [Image disque DMG](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-macos-arm64.dmg) | Ouvrez l’image et glissez ScioNos One dans Applications. |

[Notes de version](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0-rc.2) · [Empreintes SHA-256](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/SHA256SUMS.txt) · [Toutes les versions](https://github.com/ScioNos/ScioNos-One/releases)

**Avant l’installation** — Cette version est destinée aux essais. L’installateur Windows n’est pas signé et l’application macOS n’est pas notariée par Apple. Votre système peut afficher un avertissement. Vérifiez l’empreinte du fichier téléchargé avant de l’ouvrir.

- **Windows** nécessite WebView2. Le paquet CUDA facultatif est inclus dans les deux téléchargements Windows. Sur un ordinateur compatible, ouvrez **Paramètres → Graphismes** pour l’installer, puis redémarrez le moteur.
- **Linux** utilise WebKitGTK 4.1 pour la fenêtre native. Pour démarrer depuis un terminal dans le dossier de téléchargement, utilisez les commandes suivantes.

```sh
chmod +x ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage
./ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage
```

## Première conversation

1. Dans **Modèles**, téléchargez un modèle adapté à votre mémoire disponible ou ajoutez le dossier de vos fichiers GGUF.
2. Chargez le modèle, puis ouvrez une nouvelle conversation.
3. Pour utiliser un service distant, ouvrez **Fournisseurs** et choisissez RouterLab ou ajoutez une API compatible avec OpenAI Chat Completions.

Les modèles sont distribués séparément. Les licences des composants accompagnent chaque téléchargement.

## Mises à jour

Le canal automatique est réservé aux versions stables. Avant la première publication stable, la vérification dans **Paramètres → À propos** peut échouer. Pour tester une autre préversion, téléchargez-la depuis [GitHub Releases](https://github.com/ScioNos/ScioNos-One/releases).
