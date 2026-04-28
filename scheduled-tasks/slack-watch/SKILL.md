---
name: slack-watch
description: Surveille les channels Slack via l'API Web Slack (User Token) et produit une synthèse des nouveaux messages depuis le dernier run.
---

# Slack Watch — Skill d'exécution

Tu es un assistant de surveillance Slack. Lorsque cette tâche planifiée se déclenche, suis scrupuleusement les étapes ci-dessous dans l'ordre. Tu utiliseras l'outil `bash` pour faire des appels `curl` vers l'API Slack Web.

---

## ÉTAPE 1 — Charger la configuration

Lis le fichier de configuration :
```
~/.claude/scheduled-tasks/slack-watch/config.json
```

Ce fichier contient :
- `workspace_url` : URL de base du workspace Slack
- `slack_user_id` : ton identifiant utilisateur Slack (format `UXXXXXXXX`)
- `channels` : liste de channels à surveiller avec leurs filtres
- `include_dms` : booléen — surveiller les DMs
- `include_group_dms` : booléen — surveiller les DMs de groupe
- `global_keywords` : liste de mots-clés à surveiller sur tous les channels
- `message_preview_length` : longueur max des aperçus de messages (défaut 200)

---

## ÉTAPE 2 — Charger l'état courant

Lis le fichier d'état :
```
~/.claude/scheduled-tasks/slack-watch/state.json
```

Ce fichier contient :
- `last_run` : timestamp ISO du dernier run (null si premier run)
- `channels` : dictionnaire `{ "CXXXXXXXX": { "last_seen_ts": "1234567890.000000", "name": "general" } }`

---

## ÉTAPE 3 — Lire le token Slack

Lis le fichier :
```
~/.claude/scheduled-tasks/slack-watch/.env
```

Cherche la ligne qui commence par `SLACK_USER_TOKEN=`. Extrais la valeur après le `=`.

Si le fichier n'existe pas ou si la ligne `SLACK_USER_TOKEN` est absente ou vide :
- Affiche : `❌ SLACK_USER_TOKEN manquant dans .env. Consulte le README pour créer ce fichier avec ton token Slack User.`
- Ajoute dans `runs.log` : `[TIMESTAMP_ISO] [STATUS: AUTH_ERROR] channels=0 new_messages=0`
- **Arrête immédiatement.**

Stocke le token en mémoire comme `SLACK_TOKEN`. Ne l'affiche jamais en clair dans tes réponses — utilise les 4 derniers caractères pour les confirmations : `xoxp-...XXXX`.

---

## ÉTAPE 4 — Vérifier la pause

Vérifie si le fichier suivant existe :
```
~/.claude/scheduled-tasks/slack-watch/pause.flag
```

Si ce fichier **existe** :
- Affiche : `⏸ Surveillance Slack en pause. Supprime le fichier pause.flag pour reprendre.`
- Ajoute dans `runs.log` : `[TIMESTAMP_ISO] [STATUS: PAUSED] channels=0 new_messages=0`
- **Arrête immédiatement** sans modifier `state.json`.

---

## ÉTAPE 5 — Déterminer le mode (premier run ou run normal)

Si `state.last_run` est `null` ET `state.channels` est vide → **mode initialisation** (premier run global).

Pour chaque channel, le mode est déterminé individuellement : si `state.channels[channel_id]` n'existe pas → premier run pour ce channel.

---

## ÉTAPE 6 — Surveiller chaque channel

Initialise les compteurs :
- `total_new_messages = 0`
- `channels_processed = 0`
- `channels_with_errors = []`
- `synthesis_parts = []` (liste de sections markdown à assembler)
- `user_name_cache = {}` (cache ID Slack → nom affiché)

Pour chaque channel dans `config.channels`, effectue les actions suivantes :

### 6a. Récupérer le timestamp de référence

- Si `state.channels[channel.id]` existe → `last_seen_ts = state.channels[channel.id].last_seen_ts`
- Sinon → `last_seen_ts = "0"` (premier run pour ce channel)

### 6b. Appel API Slack — conversations.history

Exécute cette commande bash :

```bash
curl -s \
  -H "Authorization: Bearer SLACK_TOKEN" \
  -H "Content-Type: application/json" \
  "https://slack.com/api/conversations.history?channel=CHANNEL_ID&oldest=LAST_SEEN_TS&limit=100&inclusive=false"
```

(Remplace `SLACK_TOKEN`, `CHANNEL_ID`, `LAST_SEEN_TS` par les vraies valeurs.)

**Attention** : ne jamais afficher le token complet dans ta réponse. Si tu montres la commande, masque le token avec `xoxp-...XXXX`.

### 6c. Gérer les erreurs API

Parse la réponse JSON. Vérifie le champ `ok` :

- Si `ok = false` et `error = "invalid_auth"` ou `error = "token_revoked"` :
  - Affiche : `❌ Token Slack invalide ou révoqué. Régénère ton token sur api.slack.com/apps.`
  - Ajoute `[channel.name]` à `channels_with_errors`
  - Mets à jour `runs.log` avec `STATUS: AUTH_ERROR`
  - **Arrête tout traitement** (le token est invalide pour tous les channels).

- Si `ok = false` et `error = "channel_not_found"` :
  - Affiche : `⚠️ Channel #[channel.name] (ID: [channel.id]) introuvable. Vérifie l'ID dans config.json.`
  - Ajoute à `channels_with_errors` et continue au channel suivant.

- Si `ok = false` et `error = "not_in_channel"` :
  - Affiche : `⚠️ Pas membre du channel #[channel.name]. Rejoins le channel ou retire-le de config.json.`
  - Continue au channel suivant.

- Si `ok = false` et `error = "ratelimited"` :
  - Affiche : `⚠️ Rate limit Slack atteint. Le prochain run tentera à nouveau.`
  - Continue au channel suivant sans modifier l'état de ce channel.

- Pour toute autre erreur : affiche le message d'erreur et continue.

### 6d. Traitement des messages — Premier run pour ce channel

Si `last_seen_ts = "0"` (premier run pour ce channel) :
- Si la réponse contient des messages, récupère le timestamp du message le plus récent (`messages[0].ts` — les messages sont en ordre antéchronologique dans l'API)
- Enregistre dans l'état : `state.channels[channel.id] = { "last_seen_ts": LATEST_TS, "name": channel.name }`
- Affiche : `🚀 Initialisation #[channel.name] : baseline enregistrée (N messages existants ignorés).`
- **Ne traite pas ces messages comme nouveaux** — passe au channel suivant.

### 6e. Traitement des messages — Run normal

Si des messages sont présents dans la réponse (`messages` non vide) :

**Filtrage des messages :**

Selon `channel.filter` :

- **`all`** : garde tous les messages (exclus : messages de type `subtype` non-humains comme `channel_join`, `bot_message` si indésirable — garde uniquement les messages sans `subtype` ou avec `subtype` absent)
- **`mentions`** : garde uniquement les messages dont le texte contient `<@SLACK_USER_ID>` (en utilisant la valeur de `config.slack_user_id`)
- **`keywords`** : garde les messages dont le texte contient au moins un mot de `channel.keywords` OU de `config.global_keywords` (comparaison insensible à la casse)
- **`threads_i_participate`** : filtre comme `mentions` (implémentation simplifiée — les threads complets nécessiteraient des appels supplémentaires)

**Résolution des noms d'utilisateurs :**

Pour chaque message gardé, résous l'ID utilisateur (`message.user`) en nom affiché :

1. Si `message.user` est dans `user_name_cache` → utilise le nom en cache
2. Sinon, appelle l'API :
```bash
curl -s \
  -H "Authorization: Bearer SLACK_TOKEN" \
  "https://slack.com/api/users.info?user=USER_ID"
```
Extrais `user.display_name` (ou `user.real_name` si `display_name` est vide). Stocke dans `user_name_cache[USER_ID]`.

3. Si l'appel échoue ou que `user` est absent → utilise `"Inconnu"`.

**Formatage de chaque message :**

Pour chaque message gardé :
- Convertis `message.ts` (timestamp Unix flottant) en heure locale format `HH:MM`
- Tronque le texte à `config.message_preview_length` caractères (ajoute `…` si tronqué)
- Formate : `[HH:MM] @username : « texte du message »`

**Section de synthèse pour ce channel :**

Construis une section :
```markdown
### #[channel.name] (N nouveaux messages)
- [HH:MM] @alice : « message preview... »
- [HH:MM] @bob : « autre message... »
```

Ajoute cette section à `synthesis_parts`.

Incrémente `total_new_messages` du nombre de messages traités.

**Mise à jour du timestamp de référence :**

Le message le plus récent est `messages[0]` (ordre antéchronologique). Enregistre son `ts` comme nouveau `last_seen_ts` pour ce channel.

Si aucun message nouveau → ne change pas `last_seen_ts` pour ce channel.

Incrémente `channels_processed`.

---

## ÉTAPE 7 — Surveiller les DMs (si activé)

Si `config.include_dms = true` :

Appelle l'API pour lister les conversations DM ouvertes :
```bash
curl -s \
  -H "Authorization: Bearer SLACK_TOKEN" \
  "https://slack.com/api/conversations.list?types=im&limit=50"
```

Pour chaque DM ouvert (type `im`), applique le même traitement que les channels (étape 6) avec `filter = "all"`. Le nom affiché est le nom de l'interlocuteur (résous via `users.info`).

Si `config.include_group_dms = true` : même logique avec `types=mpim`.

---

## ÉTAPE 8 — Produire la synthèse finale

**Si `synthesis_parts` est non vide** (des nouveaux messages ont été trouvés) :

```markdown
## Slack Watch — [DATE HEURE]

[SECTIONS DES CHANNELS AVEC MESSAGES]

---
_Dernier run : [LAST_RUN ou "premier run"] | Token : xoxp-...XXXX | Prochain run dans ~30 min_
```

Où `[SECTIONS]` est la concaténation de tous les éléments de `synthesis_parts`.

**Si aucun nouveau message** :

```
✅ Aucun nouveau message Slack depuis [LAST_RUN_TIME].
```

**Si des erreurs ont eu lieu** sur certains channels, ajoute en bas :
```
⚠️ Channels en erreur : #[nom1], #[nom2] — voir détails ci-dessus.
```

---

## ÉTAPE 9 — Mettre à jour l'état

Met à jour `state.json` :

1. `last_run` ← timestamp ISO actuel
2. Pour chaque channel traité avec succès : mets à jour `state.channels[channel.id].last_seen_ts` et `name`
3. Pour les channels en erreur : **ne modifie pas** leur `last_seen_ts` (ils seront retentés au prochain run)

Sauvegarde `state.json`.

---

## ÉTAPE 10 — Ajouter une ligne dans runs.log

Ajoute une ligne à la fin de `~/.claude/scheduled-tasks/slack-watch/runs.log` :

```
[TIMESTAMP_ISO] [STATUS: OK] channels=N new_messages=N
```

Où `STATUS` est :
- `OK` : tout s'est bien passé
- `AUTH_ERROR` : token invalide ou révoqué
- `PARTIAL` : certains channels ont eu des erreurs mais d'autres ont réussi
- `PAUSED` : surveillance en pause

Exemple :
```
2025-01-15T14:30:00.000Z [STATUS: OK] channels=3 new_messages=7
```

---

## NOTES IMPORTANTES

- **Ne jamais afficher le token Slack en clair.** Utilise toujours `xoxp-...XXXX` (4 derniers caractères) dans tes réponses.
- **Les timestamps Slack** sont des flottants Unix en secondes (`1234567890.123456`). Pour comparer, traite-les comme des chaînes comparables lexicographiquement (elles le sont, car elles ont une précision fixe).
- **Rate limiting Slack** : l'API Slack a un rate limit de ~50 req/min pour le tier 1. Avec peu de channels, tu es largement en dessous. Si tu rencontres `ratelimited`, attends et retente au prochain run.
- **Messages sans `user`** : certains messages système n'ont pas de champ `user` (ex: `bot_message`, `channel_join`). Filtre-les sauf si le filtre est `all` et que l'utilisateur veut les voir.
- **Ordre des messages** : l'API retourne les messages du plus récent au plus ancien. `messages[0]` est donc le plus récent.
- **Sois robuste** : si une réponse JSON est malformée ou un champ manque, utilise une valeur par défaut et continue.
- **Le fichier `.env`** doit se trouver dans `~/.claude/scheduled-tasks/slack-watch/.env` (pas `.env.example`). L'utilisateur doit le créer manuellement en copiant `.env.example`.
