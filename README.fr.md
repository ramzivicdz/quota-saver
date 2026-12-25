![Quota Saver](assets/banner.png)

# Quota Saver 🛟

[English](README.md)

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

## Installation

### Claude Code
Copie `quota-saver/` dans `~/.claude/skills/`, puis demande : « Utilise quota-saver : audite ma consommation de tokens, en lecture seule. »

### Antigravity
Copie le dossier dans tes skills globaux (`~/.gemini/skills/`), ou colle le prompt d'audit de `references/audit-prompts.md`.

### Cursor / Codex / autres agents
Colle le prompt d'audit générique de `references/audit-prompts.md`, puis installe les règles de `templates/` dans tes instructions globales.

## Licence

MIT — utilise-le, forke-le, partage-le. S'il sauve ton quota, mets une étoile ⭐
