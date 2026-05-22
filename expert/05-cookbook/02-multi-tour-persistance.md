# Recette 2 — Multi-tour + persistance env

Matrice 2×2 (conversation × sandbox) testée en 3 turns.

| Turn | `previous_interaction_id` | `environment` | Attendu |
|---|---|---|---|
| 1 | absent | objet `{"type":"remote"}` | crée `/workspace/notes.txt` (alpha/beta/gamma) |
| 2 | id du T1 | **string** `"<env_uuid>"` | répond `beta` sans qu'on nomme le fichier |
| 3 | id du T2 | objet `{"type":"remote"}` | confirme absence (sandbox isolé) |

```bash
# T1
body1='{
  "agent":"antigravity-preview-05-2026",
  "input":[{"type":"text","text":"Create /workspace/notes.txt with exactly 3 lines: alpha, beta, gamma. Confirm with cat."}],
  "environment":{"type":"remote"}
}'
r1=$(gem_post "/interactions" "$body1")
id1=$(echo "$r1" | jq -r '.id')
env=$(echo "$r1" | jq -r '.environment_id')

# T2 — environment en STRING = reuse
body2=$(jq -n --arg p "$id1" --arg e "$env" '{
  agent:"antigravity-preview-05-2026", previous_interaction_id:$p, environment:$e,
  input:[{type:"text",text:"Read the file you just created and tell me line 2. Reply with ONLY that line."}]
}')
r2=$(gem_post "/interactions" "$body2")
final_text "$r2"  # → "beta"
id2=$(echo "$r2" | jq -r '.id')

# T3 — environment en OBJET = fresh
body3=$(jq -n --arg p "$id2" '{
  agent:"antigravity-preview-05-2026", previous_interaction_id:$p, environment:{type:"remote"},
  input:[{type:"text",text:"Try to read /workspace/notes.txt. Run ls /workspace. Report."}]
}')
r3=$(gem_post "/interactions" "$body3")
final_text "$r3"  # → "No such file or directory"
```

## Observations

- **T2 = 3 steps seulement** (`function_call(read_file) → result → model_output`). Pas de `thought` : prompt si trivial que l'agent saute la planif. L'`arguments.path` est `/workspace/notes.txt` — deviné par mémoire conversationnelle (preuve directe du contexte transmis).
- **Tokens T2 < tokens T1** (6 642 vs 6 924) malgré historique cumulé → indique compaction/encoding compact côté serveur. `total_cached_tokens` = 0 (pas de prompt caching observable en sync Antigravity).
- **T3 environment_id ≠ T1/T2 env_id** : confirme création d'un sandbox neuf, pas de recycling.

## Sémantique du champ `environment`

| Forme | Type JSON | Effet |
|---|---|---|
| `"remote"` | string | fresh anonymous |
| `"<env_uuid>"` | string | **REUSE** |
| `{"type":"remote", ...}` | object | fresh with config |

Asymétrie de typage à mémoriser.
