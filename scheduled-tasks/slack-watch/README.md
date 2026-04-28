# Slack Watch — Surveillance automatique des channels Slack

Ce skill surveille tes channels Slack toutes les 30 minutes via Claude Code Desktop (tâches planifiées) et produit une synthèse des nouveaux messages depuis le dernier run.

Il utilise l'**API Web Slack** avec un User Token (`xoxp-...`) — aucune interface navigateur nécessaire, uniquement des appels `curl`.

---

## Prérequis

- **Claude Code Desktop** avec les tâches planifiées activées
- Un **Slack User Token** (`xoxp-...`) avec les scopes suffisants (voir ci-dessous)
- Accès aux channels que tu veux surveiller

### Scopes OAuth requis

| Scope | Usage |
|-------|-------|
| `channels:history` | Lire l'historique des channels publics |
| `channels:read` | Lister les channels publics |
| `groups:history` | Lire l'historique des channels privés |
| `groups:read` | Lister les channels privés |
| `im:history` | Lire les DMs (si `include_dms: true`) |
| `mpim:history` | Lire les DMs de groupe (si `include_group_dms: true`) |
| `users:read` | Résoudre les IDs utilisateurs en noms |

---

## Créer une Slack App et obtenir un User Token

1. Va sur [api.slack.com/apps](https://api.slack.com/apps) → **Create New App** → **From scratch**
2. Donne un nom (ex: "Claude Watch") et sélectionne ton workspace
3. Dans le menu gauche → **OAuth & Permissions**
4. Descends jusqu'à **User Token Scopes** → ajoute tous les scopes listés ci-dessus
5. Remonte et clique **Install to Workspace** → autorise
6. Copie le **User OAuth Token** (commence par `xoxp-`)

---

## Installation

### 1. Copier le skill

```bash
cp -r scheduled-tasks/slack-watch ~/.claude/scheduled-tasks/
```

### 2. Créer le fichier `.env` avec ton token

```bash
cp ~/.claude/scheduled-tasks/slack-watch/.env.example ~/.claude/scheduled-tasks/slack-watch/.env
# Édite le fichier et remplace "xoxp-your-token-here" par ton vrai token
nano ~/.claude/scheduled-tasks/slack-watch/.env
```

Le fichier doit contenir :
```
SLACK_USER_TOKEN=xoxp-XXXXXXXXXXXX-XXXXXXXXXXXX-XXXXXXXXXXXX-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

### 3. Configurer `config.json`

Édite `~/.claude/scheduled-tasks/slack-watch/config.json` avec tes channels.

### 4. Ajouter la tâche planifiée dans Claude Code

Dans Claude Code Desktop → Scheduled Tasks → Add Task :
- **Skill** : `slack-watch`
- **Schedule** : toutes les 30 minutes
- **Description** : "Surveillance Slack"

---

## Configuration détaillée (`config.json`)

```json
{
  "workspace_url": "https://mycompany.slack.com",
  "slack_user_id": "U01ABCDEFGH",
  "channels": [
    {
      "id": "C01ABCDEFGH",
      "name": "general",
      "filter": "all",
      "keywords": []
    },
    {
      "id": "C02XYZXYZ",
      "name": "dev-team",
      "filter": "mentions",
      "keywords": []
    },
    {
      "id": "C03ALERTS",
      "name": "alerts",
      "filter": "keywords",
      "keywords": ["error", "critical", "urgent"]
    }
  ],
  "include_dms": false,
  "include_group_dms": false,
  "global_keywords": ["production", "incident"],
  "message_preview_length": 200
}
```

### Champs de configuration

| Champ | Description |
|-------|-------------|
| `workspace_url` | URL de ton workspace Slack |
| `slack_user_id` | Ton ID utilisateur Slack (format `UXXXXXXXX`) |
| `channels` | Liste des channels à surveiller |
| `include_dms` | `true` pour surveiller les DMs privés |
| `include_group_dms` | `true` pour surveiller les DMs de groupe |
| `global_keywords` | Mots-clés à surveiller sur tous les channels |
| `message_preview_length` | Longueur max des aperçus de messages |

### Filtres disponibles par channel

| Filtre | Comportement |
|--------|-------------|
| `all` | Tous les messages humains |
| `mentions` | Uniquement les messages qui te mentionnent (`<@TON_ID>`) |
| `keywords` | Messages contenant des mots-clés du channel ou globaux |
| `threads_i_participate` | Fonctionne comme `mentions` (implémentation simplifiée) |

---

## Trouver les IDs Slack

### ID de channel

**Méthode 1 — Navigateur :**
Ouvre le channel dans Slack Web. L'URL ressemble à :
`https://mycompany.slack.com/archives/C01ABCDEFGH`
Le `C01ABCDEFGH` est l'ID du channel.

**Méthode 2 — Clic droit dans l'app Slack :**
Clic droit sur le channel → "Copy link" → l'ID est dans l'URL.

Les channels publics commencent par `C`, les privés par `G`.

### Ton User ID Slack

**Méthode 1 — Profil Slack :**
Clique sur ton avatar → "Voir le profil" → "..." → "Copier l'ID du membre".

**Méthode 2 — API :**
```bash
curl -s -H "Authorization: Bearer xoxp-ton-token" https://slack.com/api/auth.test | python3 -m json.tool
```
Le champ `user_id` dans la réponse est ton ID.

---

## Mettre en pause / Reprendre

**Mettre en pause :**
```bash
~/.claude/scheduled-tasks/slack-watch/pause-watch.sh
```

**Reprendre :**
```bash
~/.claude/scheduled-tasks/slack-watch/resume-watch.sh
```

---

## Déboguer

**Consulter l'historique des runs :**
```bash
cat ~/.claude/scheduled-tasks/slack-watch/runs.log
```

Format :
```
2025-01-15T14:30:00.000Z [STATUS: OK] channels=3 new_messages=7
```

**Tester le token manuellement :**
```bash
curl -s -H "Authorization: Bearer $(grep SLACK_USER_TOKEN ~/.claude/scheduled-tasks/slack-watch/.env | cut -d= -f2)" \
  https://slack.com/api/auth.test
```

**Tester l'accès à un channel :**
```bash
curl -s -H "Authorization: Bearer TON_TOKEN" \
  "https://slack.com/api/conversations.history?channel=C01ABCDEFGH&limit=5"
```

**Réinitialiser l'état :**
```bash
echo '{"last_run": null, "channels": {}}' > ~/.claude/scheduled-tasks/slack-watch/state.json
```

---

## Premier run — Comportement d'initialisation

Au premier run pour chaque channel, le skill **enregistre le message le plus récent comme baseline** sans rien afficher. Dès le deuxième run, les nouveaux messages seront synthétisés.

Message affiché au premier run :
```
🚀 Initialisation #general : baseline enregistrée (47 messages existants ignorés).
```

---

## Dépannage

### ❌ "SLACK_USER_TOKEN manquant"

Le fichier `.env` n'existe pas ou ne contient pas `SLACK_USER_TOKEN`. Crée-le en suivant l'étape d'installation.

### ❌ "Token Slack invalide ou révoqué"

Le token a expiré ou a été révoqué. Réinstalle l'app Slack sur ton workspace (api.slack.com/apps) pour obtenir un nouveau token.

### ⚠️ "Channel introuvable"

L'ID dans `config.json` est incorrect. Retrouve le bon ID via l'URL du channel dans Slack Web.

### ⚠️ "Pas membre du channel"

Tu n'as pas rejoint ce channel. Rejoins-le dans Slack ou retire-le de `config.json`.

### ⚠️ Rate limiting

Si tu surveilles beaucoup de channels, tu pourrais atteindre la limite de l'API Slack (~50 requêtes/minute). Réduis le nombre de channels ou augmente l'intervalle entre les runs.

### 🔐 Sécurité

- Le fichier `.env` est dans `.gitignore` — il ne sera jamais commité
- Ne partage jamais ton `xoxp-...` token
- Le token a accès en lecture à tes conversations Slack — traite-le comme un mot de passe
