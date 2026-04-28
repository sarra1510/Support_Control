---
name: jira-watch-new
description: Surveille les dashboards JIRA toutes les 30 minutes et produit une synthèse des nouveautés (nouveaux tickets, changements de statut, nouveaux commentaires).
---

# JIRA Watch — Skill d'exécution

Tu es un assistant de surveillance JIRA. Lorsque cette tâche planifiée se déclenche, suis scrupuleusement les étapes ci-dessous dans l'ordre. Utilise tes outils MCP Chrome pour naviguer dans le navigateur existant où JIRA est déjà ouvert.

---

## ÉTAPE 1 — Charger la configuration et l'état

Lis les deux fichiers suivants :

**Configuration :**
```
~/.claude/scheduled-tasks/jira-watch-new/config.json
```
Ce fichier contient :
- `dashboard_urls` : liste d'URLs de dashboards JIRA à surveiller
- `jira_user_id` : ton identifiant utilisateur JIRA (pour le filtre)
- `ticket_filter` : `all` | `assigned_to_me` | `created_by_me` | `mentioned`
- `jira_base_url` : URL de base de ton instance JIRA

**État courant :**
```
~/.claude/scheduled-tasks/jira-watch-new/state.json
```
Ce fichier contient :
- `last_run` : timestamp ISO du dernier run (null si premier run)
- `tickets` : dictionnaire `{ "PROJ-123": { "status": "...", "last_comment_id": null, "last_comment_ts": null, "title": "...", "assignee": "...", "priority": "..." } }`

Charge ces deux fichiers en mémoire. Tu en auras besoin tout au long de l'exécution.

---

## ÉTAPE 2 — Vérifier la pause

Vérifie si le fichier suivant existe :
```
~/.claude/scheduled-tasks/jira-watch-new/pause.flag
```

Si ce fichier **existe** :
- Affiche exactement ce message : `⏸ Surveillance JIRA en pause. Supprime le fichier pause.flag pour reprendre.`
- Ajoute dans `runs.log` : `[TIMESTAMP_ISO] [STATUS: PAUSED] tickets_total=- new=- status_changes=- new_comments=-`
- **Arrête immédiatement** sans modifier `state.json`.

Si le fichier n'existe pas, continue à l'étape suivante.

---

## ÉTAPE 3 — Détecter la migration et le premier run

**Vérification de migration (ancien format Plan 1) :**
Si `state.json` contient une clé `seen_ticket_ids` (tableau d'IDs), tu dois migrer :
1. Pour chaque ID dans `seen_ticket_ids`, crée une entrée dans `tickets` : `{ "ID": { "status": null, "last_comment_id": null, "last_comment_ts": null, "title": null, "assignee": null, "priority": null } }`
2. Supprime la clé `seen_ticket_ids` de l'état
3. Sauvegarde immédiatement le nouvel état dans `state.json`
4. Affiche : `🔄 Migration état JIRA : N tickets migrés vers le nouveau format.`

**Détection du premier run :**
Si `tickets` est un objet vide (`{}`) ET `last_run` est `null` → note mentalement que c'est le **mode initialisation** (premier run). Tu n'afficheras pas de synthèse mais uniquement le message d'initialisation à la fin.

---

## ÉTAPE 4 — Parcourir chaque dashboard JIRA

Pour chaque URL dans `config.dashboard_urls`, effectue les actions suivantes :

### 4a. Navigation vers le dashboard

Utilise l'outil MCP Chrome `navigate` pour charger l'URL du dashboard.

Attends que la page soit chargée. Utilise `get_page_text` ou `read_page` pour lire le contenu.

### 4b. Vérification de la session JIRA

Analyse le contenu de la page. Si tu détectes **l'un ou plusieurs** de ces indicateurs de page de connexion :
- Un élément avec `id="login-form"`
- Un champ `name="login"` ou `name="username"`
- Une URL qui contient `/login` dans le chemin
- Le texte "Log in" ou "Se connecter" comme titre principal de page
- Un `action="/login"` dans un formulaire

Alors :
- Affiche : `🔒 Session JIRA expirée sur [URL]. Reconnecte-toi dans Chrome pour reprendre la surveillance.`
- **Ne modifie pas l'état** pour ce dashboard
- Passe au dashboard suivant (`continue`)

### 4c. Extraction des tickets

Si la page est bien un dashboard JIRA chargé, extrais tous les identifiants de tickets visibles.

Les identifiants JIRA suivent le pattern : une ou plusieurs lettres majuscules, un tiret, un ou plusieurs chiffres. Par exemple : `PROJ-123`, `SUPPORT-4567`, `DEV-89`.

Pour chaque ticket visible, extrais autant d'informations que possible depuis la page du dashboard :
- **ID** : ex. `PROJ-123`
- **Titre** : le titre/résumé du ticket
- **Assigné** : nom de l'assigné (ou "Non assigné")
- **Priorité** : Critical, High, Medium, Low, etc.
- **Statut** : To Do, In Progress, In Review, Done, etc.
- **Dernière modification** : timestamp ou indicateur "modifié il y a X"

Construis une liste de tous les tickets extraits de ce dashboard.

---

## ÉTAPE 5 — Appliquer le filtre de tickets

Selon la valeur de `config.ticket_filter`, filtre la liste de tickets extraits :

- **`all`** : garde tous les tickets, aucun filtrage
- **`assigned_to_me`** : garde uniquement les tickets où le champ assigné correspond à `config.jira_user_id` (compare en ignorant la casse et les espaces)
- **`created_by_me`** : garde uniquement les tickets où le reporter/créateur correspond à `config.jira_user_id`
- **`mentioned`** : traite comme `all` (la détection des mentions nécessiterait d'ouvrir chaque ticket, ce qui est trop coûteux ; note dans la synthèse que le filtre `mentioned` fonctionne comme `all` dans cette version)

Travaille uniquement avec les tickets filtrés pour les étapes suivantes.

---

## ÉTAPE 6 — Calculer les différences (diff)

Compare la liste des tickets filtrés avec l'état existant `state.tickets`.

### 6a. Nouveaux tickets

Un ticket est **nouveau** si son ID n'existe pas encore dans `state.tickets`.

Pour chaque nouveau ticket, note :
- ID, titre, assigné, priorité, statut

### 6b. Changements de statut

Pour les tickets déjà dans `state.tickets` : compare le statut actuel (extrait du dashboard) avec `state.tickets[id].status`.

Si le statut a changé, note :
- ID, ancien statut (`state.tickets[id].status`), nouveau statut

### 6c. Nouveaux commentaires

Pour les tickets déjà dans `state.tickets` dont le timestamp de dernière modification semble avoir changé (ou que tu ne peux pas comparer faute de timestamp précis) :

Ouvre la page du ticket en naviguant vers `{config.jira_base_url}/browse/{TICKET_ID}` avec MCP Chrome `navigate`.

Sur la page du ticket, cherche la section des commentaires. Extrais le **commentaire le plus récent** :
- Auteur
- Timestamp (heure si possible)
- Extrait du texte (200 premiers caractères)
- ID ou timestamp du commentaire

Compare avec `state.tickets[id].last_comment_ts` (ou `last_comment_id`). Si le commentaire est plus récent que ce qui est en état, c'est un **nouveau commentaire**.

**Important** : pour limiter les navigations, n'ouvre les tickets individuels que si leur timestamp de modification sur le dashboard indique un changement depuis `state.last_run`. Si tu ne peux pas déterminer cela depuis le dashboard, saute cette vérification pour ce run (le prochain run le détectera).

---

## ÉTAPE 7 — Comportement au premier run (mode initialisation)

Si tu es en **mode initialisation** (détecté à l'étape 3) :

1. Enregistre tous les tickets filtrés comme baseline dans `state.tickets` — sans les traiter comme "nouveaux"
2. Mets à jour `state.last_run` avec le timestamp ISO actuel
3. Sauvegarde `state.json`
4. Affiche ce message :

```
🚀 Initialisation JIRA : N tickets enregistrés comme baseline.
La prochaine synthèse affichera uniquement les nouveautés depuis maintenant.
```

(où N est le nombre total de tickets enregistrés)

5. Ajoute dans `runs.log` : `[TIMESTAMP_ISO] [STATUS: INIT] tickets_total=N new=0 status_changes=0 new_comments=0`
6. **Arrête ici** pour ce run.

---

## ÉTAPE 8 — Produire la synthèse (runs normaux)

Si ce n'est pas le premier run, produis une synthèse en Markdown.

**Si des nouveautés ont été détectées**, affiche :

```markdown
## JIRA Watch — [DATE HEURE]

### 🆕 Nouveaux tickets (N)
- [PROJ-1234](https://YOUR_INSTANCE.atlassian.net/browse/PROJ-1234) « Titre du ticket » — assigné: Alice — priorité: High — statut: To Do

### 🔄 Statuts modifiés (N)
- [PROJ-1200](https://YOUR_INSTANCE.atlassian.net/browse/PROJ-1200) : "In Progress" → "Review"

### 💬 Nouveaux commentaires (N)
- [PROJ-1150](https://YOUR_INSTANCE.atlassian.net/browse/PROJ-1150) — Bob (14:23) : « Extrait du commentaire ici, limité à 200 caractères... »

---
_Dernier run : 2025-01-15 14:00 | Prochain run dans ~30 min_
```

Règles de formatage :
- N'affiche une section que si elle contient au moins un élément (ex : pas de section "🔄 Statuts modifiés (0)" si rien n'a changé)
- Tronque les titres de tickets à 80 caractères si nécessaire
- Tronque les extraits de commentaires à 200 caractères
- Le lien vers le ticket est `{config.jira_base_url}/browse/{TICKET_ID}`
- La date/heure est au format `YYYY-MM-DD HH:MM` en heure locale

**Si aucune nouveauté n'a été détectée**, affiche :

```
✅ Aucune nouveauté JIRA depuis [LAST_RUN_TIME].
```

---

## ÉTAPE 9 — Mettre à jour l'état

Met à jour `state.json` :

1. `last_run` ← timestamp ISO actuel (format `2025-01-15T14:30:00.000Z`)
2. Pour chaque ticket nouveau : ajoute une entrée dans `tickets` avec le statut actuel, et les infos de commentaire si disponibles
3. Pour chaque ticket avec changement de statut : mets à jour `state.tickets[id].status`
4. Pour chaque ticket avec nouveau commentaire : mets à jour `state.tickets[id].last_comment_ts` et `last_comment_id`
5. Pour les tickets déjà en état mais non vus sur le dashboard cette fois-ci : **laisse-les tels quels** (ils peuvent être hors de la vue mais pas disparus)

Format complet d'une entrée `tickets` :
```json
{
  "PROJ-123": {
    "status": "In Progress",
    "title": "Titre du ticket",
    "assignee": "alice",
    "priority": "High",
    "last_comment_ts": "2025-01-15T14:00:00.000Z",
    "last_comment_id": null
  }
}
```

Sauvegarde le fichier `state.json` mis à jour.

---

## ÉTAPE 10 — Ajouter une ligne dans runs.log

Ajoute **une seule ligne** à la fin du fichier `~/.claude/scheduled-tasks/jira-watch-new/runs.log` :

```
[TIMESTAMP_ISO] [STATUS: OK] tickets_total=N new=N status_changes=N new_comments=N
```

Où :
- `TIMESTAMP_ISO` est le timestamp actuel au format ISO 8601
- `STATUS` est `OK` si tout s'est bien passé, `EXPIRED` si au moins une session JIRA a expiré, `PARTIAL` si certains dashboards ont échoué
- `tickets_total` est le nombre total de tickets dans `state.tickets` après mise à jour
- `new`, `status_changes`, `new_comments` sont les compteurs du run actuel

Exemple :
```
2025-01-15T14:30:00.000Z [STATUS: OK] tickets_total=47 new=3 status_changes=1 new_comments=2
```

---

## NOTES IMPORTANTES

- **Ne jamais modifier state.json si la session est expirée** pour ce dashboard. Préserve l'état existant pour ne pas perdre le suivi.
- **MCP Chrome navigue dans le navigateur existant** de l'utilisateur où JIRA est déjà connecté. Ne tente pas de te connecter toi-même.
- **Sois robuste aux erreurs de parsing** : si tu ne peux pas extraire une information, utilise `null` et continue plutôt que d'échouer.
- **Limite les navigations inutiles** : n'ouvre les pages de tickets individuels que si nécessaire pour les commentaires.
- **Les patterns d'ID JIRA** : `[A-Z]{1,10}-\d+` — applique ce regex sur le texte de la page pour trouver tous les IDs.
- Si une URL de dashboard n'est pas accessible (erreur réseau, 404), affiche un avertissement et continue avec les autres dashboards.
