<p align="center"><img src="logo.svg" width="76" alt=""></p>
<h1 align="center">ScioNos One</h1>
<p align="center"><strong>Votre intelligence artificielle. Votre matériel. Votre contrôle.</strong></p>
<p align="center"><strong>Français</strong> · <a href="README.en.md">English</a> · <a href="HISTORIQUE.fr.md">Historique</a> · <a href="https://scionos.ch">ScioNos.ch</a></p>

**ScioNos One** est une application de bureau pour exécuter des modèles d’intelligence artificielle sur votre ordinateur. Vous pouvez discuter avec un modèle, travailler sur les fichiers d’un projet avec un agent et donner à vos outils de développement accès au même modèle local.

Une fois le modèle téléchargé, vous pouvez l’utiliser hors ligne, sans compte chez un fournisseur d’IA. L’interface est disponible en français et en anglais.

## Téléchargements

| Système | Téléchargement | Installation |
| --- | --- | --- |
| Windows x64 · RC3 | [Installateur EXE](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.3/ScioNos-One-1.0.0-rc.3-Windows-x64-setup.exe) | Lancez l’installateur, puis ouvrez ScioNos One depuis le menu Démarrer. |
| Windows x64 · RC3 | [Archive portable ZIP](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.3/ScioNos-One-1.0.0-rc.3-Windows-x64.zip) | Extrayez tout le dossier avant de lancer `ScioNos One.exe`. |
| Linux x86-64 · RC2 | [AppImage](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage) | Rendez le fichier exécutable, puis ouvrez-le. |
| macOS Apple Silicon · RC2 | [Image disque DMG](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/ScioNos-One-1.0.0-rc.2-macos-arm64.dmg) | Ouvrez l’image et glissez ScioNos One dans Applications. |

**Windows RC3** · [Notes de version](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0-rc.3) · [Empreintes SHA-256](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.3/SHA256SUMS.txt) · [Toutes les versions](https://github.com/ScioNos/ScioNos-One/releases) · [Linux / macOS RC2 SHA-256](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0-rc.2/SHA256SUMS.txt)

**Avant l’installation** — Cette version est destinée aux essais. L’installateur Windows n’est pas signé et l’application macOS n’est pas notariée par Apple. Votre système peut afficher un avertissement. Vérifiez l’empreinte du fichier téléchargé avant de l’ouvrir.

- **Windows** nécessite WebView2. Le paquet CUDA facultatif est inclus dans les deux téléchargements Windows. Sur un ordinateur compatible, ouvrez **Paramètres → Graphismes** pour l’installer, puis redémarrez le moteur.
- **Linux** utilise WebKitGTK 4.1 pour la fenêtre native. Pour démarrer depuis un terminal dans le dossier de téléchargement, utilisez les commandes suivantes.

```sh
chmod +x ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage
./ScioNos-One-1.0.0-rc.2-linux-x86_64.AppImage
```

## Premier démarrage

1. Ouvrez **Modèles**. Ajoutez le dossier de vos fichiers GGUF ou choisissez un modèle à télécharger depuis Hugging Face. Les modèles sont distribués séparément.
2. Consultez **Machine** pour voir les ressources disponibles et les estimations du logiciel. Pour un premier essai, conservez la sélection automatique.
3. Chargez le modèle et ouvrez **Conversations**. Essayez par exemple « Transforme ces notes en compte rendu et distingue les décisions des questions ouvertes. »

## Comment utiliser un modèle plus grand que la mémoire disponible ?

Certains modèles, dits *Mixture of Experts* (MoE), répartissent le travail entre des groupes de paramètres appelés « experts ». Pour chaque fragment de texte généré, le modèle ne sollicite qu’une partie de ces experts.

ScioNos One peut garder les experts fréquemment utilisés en mémoire et lire les autres sur le SSD à la demande. Cela permet d’exécuter certains modèles dont le fichier dépasse la mémoire disponible. Les performances dépendent notamment du modèle, de la longueur de la conversation, de la mémoire et de la vitesse du stockage.

Dans **Machine**, vous pouvez comparer les estimations avant de modifier les réglages et choisir les périphériques chargés de lire la demande puis de produire la réponse.

## Travailler avec ScioNos One

| Pour… | Utilisez… |
| --- | --- |
| Retrouver une discussion et poursuivre un travail sur plusieurs sessions | **Projets** et **Conversations** pour organiser vos échanges et consulter l’historique. |
| Comparer des modèles GGUF | **Modèles** pour examiner les variantes, leur taille et les estimations de performance. |
| Explorer du code ou préparer une modification | **Agents** pour travailler sur des fichiers et contrôler les autorisations des outils. Des serveurs MCP peuvent fournir des outils supplémentaires. |
| Utiliser votre modèle dans Claude Code, Codex CLI ou OpenCode | **Connexions** pour configurer les applications compatibles avec le serveur local. |

## Serveur local et fournisseurs distants

**Pour les applications qui se connectent à votre ordinateur**, le serveur local prend en charge trois formats de requête.

| Protocole | Route |
| --- | --- |
| OpenAI Chat Completions | `POST /v1/chat/completions` |
| OpenAI Responses | `POST /v1/responses` |
| Anthropic Messages | `POST /v1/messages` |

**Pour envoyer une conversation à un service distant**, ouvrez **Fournisseurs** et choisissez RouterLab ou ajoutez un service compatible avec OpenAI Chat Completions. Saisissez son adresse de base, les identifiants des modèles et, si nécessaire, votre clé API.

> **Confidentialité** — Avec un modèle local, le traitement des messages s’effectue sur votre machine. Un fournisseur distant reçoit les messages que vous lui adressez. Les outils externes peuvent aussi communiquer avec leurs propres services, selon les autorisations accordées.

## De ScioNos-C à ScioNos One

Le projet démarre le **28 novembre 2026** sous le nom ScioNos-C. Les premières versions visent Windows et introduisent Atelier, un espace où la conversation occupe toute la largeur disponible. En décembre, la bêta permet de choisir séparément le matériel qui lit la demande et celui qui génère la réponse.

Le **17 décembre 2026**, ScioNos-C devient **ScioNos One**. La deuxième version candidate réunit Windows, Linux et macOS dans une même publication et introduit la vérification des futures mises à jour signées.

[Lire l’historique complet, de la première alpha à la RC3 →](HISTORIQUE.fr.md)

## Mises à jour

Le canal automatique est réservé aux versions stables. Avant la première publication stable, la vérification dans **Paramètres → À propos** peut échouer. Pour tester une autre préversion, téléchargez-la depuis [GitHub Releases](https://github.com/ScioNos/ScioNos-One/releases).

## Signaler un problème

[Ouvrez un ticket](https://github.com/ScioNos/ScioNos-One/issues/new) en indiquant la version, le système, les étapes à reproduire et le résultat attendu. Retirez les clés API, les conversations privées et les chemins personnels avant de joindre des captures ou des journaux.

Ce dépôt rassemble les téléchargements et la documentation de ScioNos One. Les archives « Source code » générées par GitHub contiennent les fichiers de ce dépôt de distribution. Les licences des composants sont fournies avec l’application.
