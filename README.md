# Support Control — Skills de surveillance JIRA & Slack

Ce dépôt contient deux skills Claude Code Desktop pour la surveillance automatique de JIRA et Slack via des tâches planifiées.

## Skills disponibles

### 📋 [jira-watch-new](./scheduled-tasks/jira-watch-new/README.md)

Surveille tes dashboards JIRA toutes les 30 minutes et produit une synthèse des nouveautés :
- 🆕 Nouveaux tickets
- 🔄 Changements de statut
- 💬 Nouveaux commentaires

Utilise **MCP Chrome** pour naviguer dans ton navigateur existant — aucune API key JIRA nécessaire.

### 💬 [slack-watch](./scheduled-tasks/slack-watch/README.md)

Surveille tes channels Slack toutes les 30 minutes et résume les nouveaux messages :
- Filtre par mentions, mots-clés ou tous les messages
- Résolution automatique des noms d'utilisateurs
- Support DMs et DMs de groupe

Utilise l'**API Web Slack** via curl avec un User Token.

---

## Structure du dépôt

```
scheduled-tasks/
├── jira-watch-new/
│   ├── SKILL.md          ← Prompt principal du skill (lu par Claude)
│   ├── config.json       ← Configuration à personnaliser
│   ├── state.json        ← État persistant (géré automatiquement)
│   ├── runs.log          ← Historique des runs
│   ├── pause-watch.sh    ← Script pour mettre en pause
│   ├── resume-watch.sh   ← Script pour reprendre
│   └── README.md         ← Documentation détaillée
└── slack-watch/
    ├── SKILL.md          ← Prompt principal du skill (lu par Claude)
    ├── .env.example      ← Template pour le token Slack (ne pas commiter .env)
    ├── config.json       ← Configuration à personnaliser
    ├── state.json        ← État persistant (géré automatiquement)
    ├── runs.log          ← Historique des runs
    ├── pause-watch.sh    ← Script pour mettre en pause
    ├── resume-watch.sh   ← Script pour reprendre
    └── README.md         ← Documentation détaillée
```

---

## Installation rapide

```bash
# 1. Clone ce dépôt
git clone https://github.com/sarra1510/Support_Control.git
cd Support_Control

# 2. Copie les skills dans Claude Code Desktop
cp -r scheduled-tasks/jira-watch-new ~/.claude/scheduled-tasks/
cp -r scheduled-tasks/slack-watch ~/.claude/scheduled-tasks/

# 3. Configure JIRA
nano ~/.claude/scheduled-tasks/jira-watch-new/config.json

# 4. Configure Slack
cp ~/.claude/scheduled-tasks/slack-watch/.env.example ~/.claude/scheduled-tasks/slack-watch/.env
nano ~/.claude/scheduled-tasks/slack-watch/.env
nano ~/.claude/scheduled-tasks/slack-watch/config.json

# 5. Rendre les scripts exécutables
chmod +x ~/.claude/scheduled-tasks/jira-watch-new/*.sh
chmod +x ~/.claude/scheduled-tasks/slack-watch/*.sh

# 6. Ajouter les tâches planifiées dans Claude Code Desktop
#    Settings → Scheduled Tasks → Add Task → choisir le skill
```

---

## Architecture

Ces skills utilisent le système de **tâches planifiées** de Claude Code Desktop :

- Chaque skill est un fichier `SKILL.md` avec du YAML frontmatter et des instructions détaillées que Claude exécute
- L'état est persisté dans `state.json` entre les runs
- La configuration utilisateur est dans `config.json`
- Les logs sont dans `runs.log`

**JIRA Watch** utilise MCP Chrome (outil de contrôle du navigateur) pour naviguer dans JIRA en restant dans la session utilisateur existante.

**Slack Watch** utilise `curl` via l'outil bash de Claude pour appeler directement l'API Web Slack.

---

## Sécurité

- `.env` (tokens Slack) est dans `.gitignore` — ne jamais commiter
- `*.flag` (fichiers de pause) sont ignorés
- Aucun secret JIRA n'est nécessaire — le skill utilise la session navigateur existante