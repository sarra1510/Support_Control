# JIRA Watch — Surveillance automatique des dashboards JIRA

Ce skill surveille tes dashboards JIRA toutes les 30 minutes via Claude Code Desktop (tâches planifiées) et produit une synthèse des nouveautés : nouveaux tickets, changements de statut, nouveaux commentaires.

Il utilise **MCP Chrome** pour naviguer dans ton navigateur existant où JIRA est déjà connecté — aucune gestion de credentials JIRA nécessaire.

---

## Prérequis

- **Claude Code Desktop** avec les tâches planifiées activées
- **MCP Chrome** connecté à Claude Code Desktop (le navigateur doit être ouvert et connecté à JIRA)
- Une session JIRA active dans Chrome (connecté à ton instance JIRA)
- Au moins un dashboard JIRA accessible

---

## Installation

### 1. Copier le skill

```bash
cp -r scheduled-tasks/jira-watch-new ~/.claude/scheduled-tasks/
```

### 2. Configurer `config.json`

Édite `~/.claude/scheduled-tasks/jira-watch-new/config.json` :

```json
{
  "dashboard_urls": [
    "https://mycompany.atlassian.net/jira/dashboards/12345"
  ],
  "jira_user_id": "abc123def456",
  "ticket_filter": "all",
  "jira_base_url": "https://mycompany.atlassian.net"
}
```

**Comment trouver ton `jira_user_id` :**
- Va dans JIRA → ton profil → l'URL contient ton ID
- Ou : `https://mycompany.atlassian.net/rest/api/3/myself` (connecté en navigateur)

**Comment trouver l'ID d'un dashboard :**
- Ouvre le dashboard dans JIRA → l'URL contient l'ID numérique

### 3. Ajouter la tâche planifiée dans Claude Code

Dans Claude Code Desktop → Scheduled Tasks → Add Task :
- **Skill** : `jira-watch-new`
- **Schedule** : toutes les 30 minutes (ou selon ta préférence)
- **Description** : "Surveillance JIRA"

---

## Configuration détaillée (`config.json`)

| Champ | Description | Exemple |
|-------|-------------|---------|
| `dashboard_urls` | Liste d'URLs de dashboards JIRA à surveiller | `["https://...atlassian.net/jira/dashboards/123"]` |
| `jira_user_id` | Ton ID utilisateur JIRA (pour les filtres) | `"abc123"` |
| `ticket_filter` | Filtre sur les tickets à surveiller | `"all"` |
| `jira_base_url` | URL de base de ton instance JIRA | `"https://company.atlassian.net"` |

**Valeurs de `ticket_filter` :**
- `all` — surveille tous les tickets visibles sur le dashboard
- `assigned_to_me` — uniquement les tickets qui te sont assignés
- `created_by_me` — uniquement les tickets que tu as créés
- `mentioned` — tous les tickets (équivalent à `all` dans la version actuelle)

---

## Format de `state.json`

Le fichier d'état est géré automatiquement. Sa structure :

```json
{
  "last_run": "2025-01-15T14:30:00.000Z",
  "tickets": {
    "PROJ-123": {
      "status": "In Progress",
      "title": "Titre du ticket",
      "assignee": "alice",
      "priority": "High",
      "last_comment_ts": "2025-01-15T14:00:00.000Z",
      "last_comment_id": null
    }
  }
}
```

Ne modifie pas ce fichier manuellement sauf pour réinitialiser (voir ci-dessous).

---

## Premier run — Comportement d'initialisation

Au premier run, le skill **n'affiche pas de nouveautés** mais enregistre l'état actuel comme baseline. Le message affiché :

```
🚀 Initialisation JIRA : 47 tickets enregistrés comme baseline.
La prochaine synthèse affichera uniquement les nouveautés depuis maintenant.
```

Dès le deuxième run, les vrais différentiels seront affichés.

---

## Mettre en pause / Reprendre

**Mettre en pause :**
```bash
~/.claude/scheduled-tasks/jira-watch-new/pause-watch.sh
```
Ou manuellement : `touch ~/.claude/scheduled-tasks/jira-watch-new/pause.flag`

**Reprendre :**
```bash
~/.claude/scheduled-tasks/jira-watch-new/resume-watch.sh
```

Quand la surveillance est en pause, chaque run affiche `⏸ Surveillance JIRA en pause.` sans modifier l'état.

---

## Déboguer

**Consulter l'historique des runs :**
```bash
cat ~/.claude/scheduled-tasks/jira-watch-new/runs.log
```

Format d'une ligne de log :
```
2025-01-15T14:30:00.000Z [STATUS: OK] tickets_total=47 new=3 status_changes=1 new_comments=2
```

**Consulter l'état courant :**
```bash
cat ~/.claude/scheduled-tasks/jira-watch-new/state.json | python3 -m json.tool
```

**Réinitialiser le suivi** (recommencer à zéro) :
```bash
echo '{"last_run": null, "tickets": {}}' > ~/.claude/scheduled-tasks/jira-watch-new/state.json
```

---

## Dépannage

### 🔒 "Session JIRA expirée"

**Symptôme :** Le log indique `STATUS: EXPIRED` ou tu vois le message "Session JIRA expirée".

**Solution :** Reconnecte-toi à JIRA dans Chrome. La prochaine fois que la tâche se déclenchera, elle reprendra normalement. L'état n'est pas modifié pendant l'expiration, donc rien ne sera perdu.

### 🔍 "Aucun ticket trouvé sur le dashboard"

**Causes possibles :**
1. Le dashboard est vide (normal)
2. La page ne charge pas les tickets immédiatement (JIRA peut être lent)
3. L'URL du dashboard est incorrecte

**Solution :** Vérifie l'URL du dashboard dans `config.json`. Assure-toi que le dashboard contient bien des gadgets avec des listes de tickets.

### 🔄 Migration depuis l'ancien format

Si tu utilises une ancienne version du skill avec `seen_ticket_ids` dans `state.json`, la migration est automatique au premier run. Un message de confirmation s'affichera.

### ⚠️ Tickets non détectés

Le skill extrait les IDs JIRA avec le pattern `[A-Z]+-\d+` depuis le texte de la page. Si les tickets de ton projet ont un format particulier (ex: chiffres seulement), vérifie que les IDs sont bien au format standard JIRA.
