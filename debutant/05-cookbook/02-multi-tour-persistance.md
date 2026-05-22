# Recette 2 — Multi-tour avec persistance du sandbox

## Objectif
Enchaîner 3 appels en gardant **séparément** le contexte conversationnel et l'état du sandbox.

- **Tour 1** : sandbox neuf + conv neuve → l'agent crée `/workspace/notes.txt` (3 lignes : alpha, beta, gamma)
- **Tour 2** : **même conv** + **même sandbox** → on demande "ligne 2" sans nommer le fichier → l'agent répond **`beta`**
- **Tour 3** : **même conv** + **sandbox neuf** → le fichier n'existe pas, l'agent le confirme

Ce test prouve que **conversation** et **état du sandbox** sont 2 dimensions **indépendantes**.

## Les 3 scripts

### `turn1.sh` (créer le fichier)

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

body='{
  "agent": "antigravity-preview-05-2026",
  "input": [{"type":"text","text":"Create a file /workspace/notes.txt containing exactly these 3 lines:\n- alpha\n- beta\n- gamma\n\nConfirm the file exists by running `cat /workspace/notes.txt`."}],
  "environment": {"type": "remote"}
}'

response=$(gem_post "/interactions" "$body")
save_response "turn1" "$response"
state_set TURN1_INTERACTION_ID "$(echo "$response" | jq -r '.id')"
state_set TURN1_ENVIRONMENT_ID "$(echo "$response" | jq -r '.environment_id')"
final_text "$response"
```

### `turn2.sh` (même conv, même sandbox)

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

prev=$(state_get TURN1_INTERACTION_ID)
env=$(state_get TURN1_ENVIRONMENT_ID)

# ⚠️ environment passé en STRING = réutilise le sandbox existant
body=$(jq -n --arg prev "$prev" --arg env "$env" '{
  agent: "antigravity-preview-05-2026",
  previous_interaction_id: $prev,
  environment: $env,
  input: [{type:"text", text:"Read the file you just created and tell me what is on line 2. Reply with ONLY the content of that line."}]
}')

response=$(gem_post "/interactions" "$body")
save_response "turn2" "$response"
state_set TURN2_INTERACTION_ID "$(echo "$response" | jq -r '.id')"
final_text "$response"
```

### `turn3.sh` (même conv, sandbox neuf)

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

prev=$(state_get TURN2_INTERACTION_ID)

# ⚠️ environment passé en OBJET = nouveau sandbox
body=$(jq -n --arg prev "$prev" '{
  agent: "antigravity-preview-05-2026",
  previous_interaction_id: $prev,
  environment: {type: "remote"},
  input: [{type:"text", text:"Try to read /workspace/notes.txt again. Does it exist in this sandbox? Run `ls /workspace` and report what you see."}]
}')

response=$(gem_post "/interactions" "$body")
save_response "turn3" "$response"
final_text "$response"
```

## Lancement

```bash
./turn1.sh    # → crée notes.txt
./turn2.sh    # → doit répondre "beta"
./turn3.sh    # → doit confirmer que le fichier n'existe pas
```

## Résultats attendus

- **Turn 1** : ~5 steps, l'agent fait `mkdir -p /workspace`, écrit le fichier via heredoc, fait `cat` pour confirmer
- **Turn 2** : ~3 steps seulement. Réponse exacte : **`beta`**. Bizarrement, l'agent utilise `read_file({path:"/workspace/notes.txt"})` directement, sans avoir besoin qu'on lui rappelle le chemin — preuve qu'il s'en souvient via `previous_interaction_id`.
- **Turn 3** : ~7 steps. L'agent fait `list_files(/)` puis `ls -la /workspace` et confirme que le dossier n'existe pas dans ce sandbox neuf.

## Le piège du typage `environment`

C'est non-évident : **le même champ accepte 3 types différents** :

| Valeur | Effet |
|---|---|
| string `"remote"` | sandbox neuf, anonyme |
| string `"env_<uuid>"` | **réutilise** un sandbox existant |
| objet `{"type":"remote", "sources":[...]}` | sandbox neuf avec sources montées |

**Donc** : pour réutiliser, passe l'env_id **en string**. Pour créer du neuf, passe un **objet**.

## Pièges
- Une `previous_interaction_id` invalide donne une 400.
- Un `environment_id` qui a été supprimé (>7 jours d'inactivité) donne aussi une erreur.
- Le sandbox est mis en **snapshot** après 15 min d'inactivité — il est ré-éveillable mais avec une latence de cold start.
