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
.claude/
└── settings.json         ← Configuration des tâches planifiées (à copier dans ~/.claude/)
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

# 2. Crée le dossier cible si nécessaire
mkdir -p ~/.claude/scheduled-tasks/

# 3. Copie les skills (sans écraser si le dossier existe déjà)
cp -rn scheduled-tasks/jira-watch-new ~/.claude/scheduled-tasks/
cp -rn scheduled-tasks/slack-watch ~/.claude/scheduled-tasks/
```

> **⚠️ Si le dossier existe déjà :** `cp -rn` ne remplace jamais les fichiers existants.  
> Si tu veux forcer la mise à jour d'un skill, supprime d'abord l'ancien dossier :  
> `rm -rf ~/.claude/scheduled-tasks/jira-watch-new && cp -r scheduled-tasks/jira-watch-new ~/.claude/scheduled-tasks/`

```bash
# 4. Configure JIRA
nano ~/.claude/scheduled-tasks/jira-watch-new/config.json

# 5. Configure Slack
cp ~/.claude/scheduled-tasks/slack-watch/.env.example ~/.claude/scheduled-tasks/slack-watch/.env
nano ~/.claude/scheduled-tasks/slack-watch/.env
nano ~/.claude/scheduled-tasks/slack-watch/config.json

# 6. Rendre les scripts exécutables
chmod +x ~/.claude/scheduled-tasks/jira-watch-new/*.sh
chmod +x ~/.claude/scheduled-tasks/slack-watch/*.sh

# 7. Enregistrer les tâches planifiées via settings.json
cp .claude/settings.json ~/.claude/settings.json
```

> **Note :** Le fichier `.claude/settings.json` à la racine du dépôt contient déjà les deux tâches préconfigurées. Si tu as déjà un `~/.claude/settings.json`, fusionne manuellement le bloc `"scheduledTasks"` plutôt que de l'écraser.

### Configuration manuelle de `~/.claude/settings.json`

Si tu préfères configurer manuellement, ajoute ce bloc dans ton `~/.claude/settings.json` :

```json
{
  "scheduledTasks": [
    {
      "name": "Surveillance JIRA",
      "prompt": "Lis le fichier ~/.claude/scheduled-tasks/jira-watch-new/SKILL.md et exécute toutes les instructions qu'il contient, dans l'ordre.",
      "schedule": "*/30 * * * *"
    },
    {
      "name": "Surveillance Slack",
      "prompt": "Lis le fichier ~/.claude/scheduled-tasks/slack-watch/SKILL.md et exécute toutes les instructions qu'il contient, dans l'ordre.",
      "schedule": "*/30 * * * *"
    }
  ]
}
```

> **`schedule`** utilise la syntaxe cron standard : `*/30 * * * *` = toutes les 30 minutes.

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