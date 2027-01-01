<p align="center"><img src="logo.svg" width="76" alt=""></p>
<h1 align="center">ScioNos One</h1>
<p align="center"><strong>Votre intelligence artificielle. Votre matériel. Votre contrôle.</strong></p>
<p align="center"><strong>Français</strong> · <a href="README.en.md">English</a> · <a href="HISTORIQUE.fr.md">Historique</a> · <a href="https://scionos.ch">ScioNos.ch</a></p>

**ScioNos One** est une application de bureau pour exécuter des modèles d’intelligence artificielle sur votre ordinateur. Vous pouvez discuter avec un modèle, travailler sur les fichiers d’un projet avec un agent et donner à vos outils de développement accès au même modèle local.

Une fois le modèle téléchargé, vous pouvez l’utiliser hors ligne, sans compte chez un fournisseur d’IA. L’interface est disponible en français et en anglais.

## Téléchargements · ScioNos One 1.0.0

Choisissez le fichier qui correspond à votre ordinateur. L’application utilise le moteur BigMoeOnEdge 0.61.0. Les modèles se téléchargent séparément.

| Système | Téléchargement | Installation |
| --- | --- | --- |
| Windows x64 | [Installateur EXE](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0/ScioNos-One-1.0.0-Windows-x64-setup.exe) | Lancez l’installateur, puis ouvrez ScioNos One depuis le menu Démarrer. WebView2 est requis. |
| Linux x86-64 | [AppImage](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0/ScioNos-One-1.0.0-linux-x86_64.AppImage) | Rendez le fichier exécutable, puis ouvrez-le. La fenêtre utilise WebKitGTK 4.1. |
| macOS Apple Silicon | [Image disque DMG](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0/ScioNos-One-1.0.0-macos-arm64.dmg) | Ouvrez l’image et glissez ScioNos One dans Applications. |

[Notes de version](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0) · [Empreintes SHA-256](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0/SHA256SUMS.txt) · [Toutes les versions](https://github.com/ScioNos/ScioNos-One/releases)

Avant l’installation, comparez l’empreinte SHA-256 du fichier téléchargé à celle qui figure dans `SHA256SUMS.txt`. Si le système affiche un avertissement, vérifiez la provenance du fichier avant de poursuivre.

### Accélération NVIDIA facultative

Un pilote NVIDIA compatible est nécessaire pour utiliser CUDA. Vous pouvez commencer sans ce module.

- **Windows** — Le module est inclus dans l’installateur. Ouvrez **Paramètres → Graphismes** pour l’installer, puis redémarrez le moteur.
- **Linux** — Téléchargez le [module CUDA pour Linux x86-64](https://github.com/ScioNos/ScioNos-One/releases/download/v1.0.0/scionos-c-cuda-1.0.0-linux-x86_64.tar.gz) en complément de l’AppImage. Fermez ScioNos One et extrayez le contenu de l’archive dans `~/.local/share/scionos-c/backends/cuda/` ou, si vous avez défini `XDG_DATA_HOME`, dans `$XDG_DATA_HOME/scionos-c/backends/cuda/`. Utilisez un dossier vide pour éviter de mélanger les versions. Relancez l’application et vérifiez les périphériques dans **Paramètres → Graphismes**.

### Lancer l’AppImage depuis un terminal

Dans le dossier de téléchargement, exécutez les commandes suivantes.

```sh
chmod +x ScioNos-One-1.0.0-linux-x86_64.AppImage
./ScioNos-One-1.0.0-linux-x86_64.AppImage
```

## Premier démarrage

1. Sur l’**Accueil**, cliquez sur **Choisir un modèle local**. Si vous avez déjà un fichier GGUF, cliquez sur **J’ai déjà un fichier de modèle** et sélectionnez son dossier.
2. Consultez l’espace disque et la mémoire nécessaires. Pour un premier essai, gardez les réglages automatiques. Téléchargez le modèle proposé ou cliquez sur **Charger** dans **Modèles** pour utiliser un fichier existant.
3. Une fois le modèle prêt, essayez une première question, par exemple « Comment expliquer un arc-en-ciel à un enfant de huit ans en trois phrases ? »

Pour retrouver une configuration qui vous convient, ouvrez **Modèles** ou **Machine**. Vous pouvez consulter les réglages des 24 dernières exécutions et recharger un modèle avec son plan de calcul.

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

**Pour envoyer une conversation à un service distant**, ouvrez **RouterLab** ou utilisez **Fournisseurs** pour ajouter un service compatible avec OpenAI Chat Completions. Saisissez son adresse de base, les identifiants des modèles et, si nécessaire, votre clé API.

> **Confidentialité** — Avec un modèle local, le traitement des messages s’effectue sur votre machine. Un fournisseur distant reçoit les messages que vous lui adressez. Les outils externes peuvent aussi communiquer avec leurs propres services, selon les autorisations accordées.

## De ScioNos-C à ScioNos One

Le projet démarre le **28 novembre 2026** sous le nom ScioNos-C. Les premières versions visent Windows et introduisent Atelier, un espace où la conversation occupe toute la largeur disponible. En décembre, la bêta permet de choisir séparément le matériel qui lit la demande et celui qui génère la réponse.

Le **17 décembre 2026**, ScioNos-C devient **ScioNos One**. La deuxième version candidate réunit Windows, Linux et macOS dans une même publication et introduit la vérification des futures mises à jour signées.

[Lire l’historique complet, de la première alpha à la version 1.0.0 →](HISTORIQUE.fr.md)

## Mises à jour

Consultez la version installée dans **Paramètres → À propos**. Vous pouvez aussi télécharger la dernière version pour votre système sur [GitHub Releases](https://github.com/ScioNos/ScioNos-One/releases).

## Signaler un problème

[Ouvrez un ticket](https://github.com/ScioNos/ScioNos-One/issues/new) en indiquant la version, le système, les étapes à reproduire et le résultat attendu. Retirez les clés API, les conversations privées et les chemins personnels avant de joindre des captures ou des journaux.

Ce dépôt rassemble les téléchargements et la documentation de ScioNos One. Les archives « Source code » générées par GitHub contiennent les fichiers de ce dépôt de distribution. Les licences des composants sont fournies avec l’application.
