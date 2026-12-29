![Quota Saver](assets/banner.png)

# Quota Saver 🛟

[![Licence : MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Dernière version](https://img.shields.io/github/v/release/ramzivicdz/quota-saver)](https://github.com/ramzivicdz/quota-saver/releases/latest)
[![Dernier commit](https://img.shields.io/github/last-commit/ramzivicdz/quota-saver)](https://github.com/ramzivicdz/quota-saver/commits/main)

[English](README.md)

**⬇️ [Télécharger Quota Saver (zip, dernière version)](https://github.com/ramzivicdz/quota-saver/releases/latest)** — aucun code à toucher. Tu dézippes, tu copies le dossier dans les skills de ton agent, c'est fini.

**Ton agent IA mange ton quota en 2 heures ? Ce skill trouve pourquoi, avec des chiffres, et le corrige, sans rien supprimer.**

Compatible avec tous les outils d'agents (Claude Code, Antigravity, Cursor, Codex, Windsurf, Copilot…) et tous les types de projets. Chaque fuite de quota est différente ; ce skill audite la carte complète avant de toucher quoi que ce soit.

![Démo](assets/demo.gif)

## Ce qu'il audite

- **Modèles** : gros modèle pour tout, modes High, sous-agents et swarms parallèles
- **Conversations** : fils marathon, reprises périmées, projets en parallèle
- **Socle de démarrage** : prompt système, outils, serveurs MCP inutilisés, packs de plugins/skills, budgets de personnalisation, règles globales gonflées
- **Contexte projet** : lectures de dossiers entiers, dossiers générés/média/données, règles d'ignore absentes
- **Sorties d'outils** : logs géants, lectures complètes, relectures
- **Automatisations** : tâches dupliquées ou trop fréquentes, publication sans validation
- **Habitudes** : boucles de tests complètes, réécritures au lieu de diffs

## Ce qu'il installe

1. **Règle modèle par tâche** : l'agent classe chaque tâche (LÉGÈRE ou GROS CHANTIER) et te demande de basculer avant de commencer. Tu restes le chef.
2. **Conversations fraîches** : fichier d'état + redémarrage proposé à 100k de contexte, obligatoire à 150k.
3. **Ménage réversible** : désactiver les packs, ranger les skills inutiles, connecteurs éteints par défaut avec rappels activer/désactiver. **Rien n'est supprimé, jamais.**
4. **Installation à la carte** : seulement les parties du pack qui servent à tes projets.
5. **Nettoyage des caches avec permission** : liste avec tailles, demande avant de toucher.
6. **Vérification** : chiffres avant/après, honnêtes même quand un ménage ne gagne rien.

## C'est sûr ? Ce qu'il ne fait PAS

Quota Saver, c'est du Markdown : des règles et des prompts. Aucun
exécutable, aucun installateur, aucun compte, aucune clé API, rien
n'est envoyé nulle part.

- **Audit d'abord, en lecture seule.** Il mesure et te rapporte avant
  de toucher quoi que ce soit. Tu valides chaque étape.
- **Rien n'est supprimé, jamais.** Désactiver, archiver, ranger dans
  un dossier `-off`. Tout est réversible en moins d'une minute.
- **Tu restes le chef des modèles.** L'agent classe chaque tâche et te
  demande de basculer ; il ne brûle jamais le gros modèle en silence.
- **Chiffres honnêtes.** Faits mesurés séparés des estimations, y
  compris « ce ménage n'a rien gagné » quand c'est la vérité.
- Un bug ou une fuite de quota manquée ?
  [Ouvre une Issue](https://github.com/ramzivicdz/quota-saver/issues) —
  réponse et fermeture en public.

## Installation

### Le plus simple : télécharger le zip (sans code)

1. Va dans **[Releases → Latest](https://github.com/ramzivicdz/quota-saver/releases/latest)**
2. Dans **Assets**, télécharge `quota-saver.zip` (pas le zip du code source)
3. Dézippe, puis copie le dossier `quota-saver/` comme ci-dessous selon ton outil

### Ou laisse ton IA l'installer

Donne le lien de ce dépôt à ton agent et dis-lui : « Installe-moi ce
skill : lis d'abord le README, explique-moi ce que tu vas copier et
où, puis installe. Audit en lecture seule d'abord, ne supprime rien. »

### Claude Code
Copie `quota-saver/` dans `~/.claude/skills/`, puis demande : « Utilise quota-saver : audite ma consommation de tokens, en lecture seule. »

### Antigravity
Copie le dossier dans tes skills globaux (`~/.gemini/skills/`), ou colle le prompt d'audit de `references/audit-prompts.md`.

### Cursor / Codex / autres agents
Colle le prompt d'audit générique de `references/audit-prompts.md`, puis installe les règles de `templates/` dans tes instructions globales.

## Licence

MIT — utilise-le, forke-le, partage-le, même dans tes projets
commerciaux (garde la mention de licence ; aucune garantie). S'il
sauve ton quota, mets une étoile ⭐ et raconte tes chiffres
avant/après dans une Issue.
