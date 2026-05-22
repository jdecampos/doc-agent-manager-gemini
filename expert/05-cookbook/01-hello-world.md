# Recette 1 — Hello World

Antigravity sync, tâche minimaliste (Python + I/O fichier).

```bash
source _common/lib.sh

body='{
  "agent": "antigravity-preview-05-2026",
  "input": [{"type":"text","text":"Write a Python script that generates the first 20 Fibonacci numbers and saves them to fibonacci.txt. Then read the file and print its contents."}],
  "environment": {"type":"remote"}
}'
response=$(gem_post "/interactions" "$body")
save_response create "$response"
state_set INTERACTION_ID "$(echo "$response" | jq -r '.id')"
state_set ENVIRONMENT_ID "$(echo "$response" | jq -r '.environment_id')"
final_text "$response"
```

## Sortie observée

| Métrique | Valeur |
|---|---|
| Latence | ~20s |
| Steps | 8 : `thought → function_call(write_file) → function_result → code_execution_call(python) → code_execution_result → function_call(read_file) → function_result → model_output` |
| Total tokens | ~15k (input ~14k — system prompt Antigravity gros) |
| Coût | ~$0.05 |

## Snapshot download

```bash
env_id=$(state_get ENVIRONMENT_ID)
curl -sSL -o snapshot.tar \
  -H "x-goog-api-key: $GEMINI_API_KEY" -H "Api-Revision: 2026-05-20" \
  "$GEM_BASE_URL/files/environment-$env_id:download?alt=media"
tar -xf snapshot.tar
```

Snapshot ici = ~3.5 KB (delta `/workspace` uniquement). 2 fichiers : `generate_fibonacci.py` (408 B) + `fibonacci.txt` (64 B).
