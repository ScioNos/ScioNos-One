[← Présentation](README.md) · [English](HISTORY.en.md)

# De ScioNos-C à ScioNos One

Le projet ScioNos-C démarre le 28 novembre 2026. Les premières versions se concentrent sur l’utilisation de modèles locaux sous Windows. En décembre, l’interface Atelier, le choix des périphériques de calcul et la distribution sur trois systèmes deviennent les principaux jalons du projet.

Les dates des versions alpha et bêta proviennent du journal de développement. Les dates de compilation et de publication sont indiquées séparément.

## 4 décembre 2026 · 0.1.0-alpha.1 — Première version portable

ScioNos-C réunit la navigation et l’historique dans une barre latérale. Les utilisateurs peuvent rechercher une conversation, identifier le modèle actif et basculer entre le français et l’anglais. La préparation de l’archive Windows portable est consignée le 5 décembre.

## 7 décembre · 0.2.0-alpha.1 — Atelier

Le Bureau rassemble les conversations récentes, le modèle utilisé et les mesures de vitesse disponibles. L’historique s’ouvre à la demande. La palette de commandes, accessible avec Ctrl+K, permet de changer d’écran en laissant davantage de place à la conversation.

## 7 décembre · 0.3.0-alpha.1 — Réglages automatiques

Cette étape corrige la prise en compte des mesures matérielles enregistrées et la configuration de la génération spéculative MTP. Elle évite aussi de lancer ensemble des essais incompatibles au premier chargement. L’interface Atelier est conservée.

## 9 décembre · 0.4.0-alpha.1 — Une version pour Mac

La répartition du modèle sur plusieurs cartes graphiques tient mieux compte de la mémoire nécessaire à la génération spéculative. Une suggestion du Bureau ouvre désormais un brouillon modifiable. GitHub Actions produit une version Metal pour Mac Apple Silicon.

## 11 décembre · 0.5.0-beta.1 — Choix du matériel

La première bêta permet de choisir séparément les périphériques utilisés pour lire la demande et pour générer la réponse. Le mode automatique reste disponible. Le 14 décembre, GitHub Actions produit la version macOS. L’annonce de la bêta propose des téléchargements pour Windows x64 et Mac Apple Silicon.

## 14 au 17 décembre · 1.0.0-rc.1 — Nouvelle interface

La branche RC1 est créée le 14 décembre. Le 17, la nouvelle interface bilingue regroupe les projets, les conversations, la bibliothèque de modèles et les connexions aux agents. L’annonce réserve cette première version candidate à Windows x64.

## 17 décembre · 1.0.0-rc.2 — ScioNos-C devient ScioNos One

ScioNos One paraît sur GitHub pour Windows x64, Linux x86-64 et macOS Apple Silicon. Windows propose un installateur et une archive portable. Linux reçoit une AppImage et macOS une image disque DMG.

Les paramètres séparent désormais les réglages graphiques des informations sur l’application. L’assistant matériel guide le choix des périphériques. La version française comprend 109 descriptions de paramètres traduites. Le canal de mise à jour vérifie la signature des futurs manifestes stables et l’empreinte des fichiers téléchargés. L’utilisateur lance lui-même l’installation.

[Consulter la préversion publique et ses téléchargements](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0-rc.2)

## 23 décembre 2026 · 1.0.0-rc.3 — Windows x64

BigMoeOnEdge 0.58.0 apporte la prise en charge de NemoChonk, le réglage des adaptateurs LoRA et une meilleure planification de la mémoire. Les deux distributions Windows incluent CPU, Vulkan et le pack CUDA 13.3 facultatif hors ligne. Linux et macOS restent en RC2.

[ScioNos One 1.0.0-rc.3](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0-rc.3)

## 1ᵉʳ janvier 2027 · 1.0.0 — Première version stable

ScioNos One réunit à nouveau Windows x64, Linux x86-64 et macOS Apple Silicon dans une même version. Sur Windows, l’installateur inclut le module NVIDIA CUDA facultatif. Sur Linux, ce module se télécharge séparément de l’AppImage.

Dès l’accueil, vous pouvez choisir un modèle local, ouvrir un dossier de fichiers GGUF ou passer par un fournisseur en ligne. L’assistant vous accompagne jusqu’à la première conversation. Les brouillons restent séparés par projet, agent et destination.

Avec BigMoeOnEdge 0.61.0, **Modèles** et **Machine** conservent les 24 dernières exécutions. Vous pouvez consulter les réglages d’une exécution et recharger le modèle avec le même plan de calcul, sans relancer les mesures matérielles. Lors d’une longue tâche interactive, l’agent peut vous demander s’il doit continuer et reprendre avec le contexte déjà chargé.

[Notes de version et téléchargements de ScioNos One 1.0.0](https://github.com/ScioNos/ScioNos-One/releases/tag/v1.0.0)
