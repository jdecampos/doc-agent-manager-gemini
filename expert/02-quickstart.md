# 2. Quickstart

## Setup en 30 secondes

```bash
# .env à la racine
echo 'GEMINI_API_KEY=AIza...' > .env
echo '.env' >> .gitignore

# vérifier que jq est là
jq --version || brew install jq
```

## Helper canonique — `_common/lib.sh`

Tous les exemples suivants supposent ce helper sourcé. Copie-le dans `_common/lib.sh` (relatif au répertoire d'où tu lances tes scripts) :

```bash
#!/usr/bin/env bash
# Helpers partagés.
set -euo pipefail

_lib_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT_DIR="$(cd "$_lib_dir/.." && pwd)"

# Charge .env de la racine
if [[ -f "$ROOT_DIR/.env" ]]; then
  set -a; source "$ROOT_DIR/.env"; set +a
fi

[[ -z "${GEMINI_API_KEY:-}" ]] && { echo "❌ GEMINI_API_KEY manquant" >&2; exit 1; }
command -v jq >/dev/null || { echo "❌ jq manquant" >&2; exit 1; }

GEM_BASE_URL="${GEM_BASE_URL:-https://generativelanguage.googleapis.com/v1beta}"
GEM_API_REVISION="${GEM_API_REVISION:-2026-05-20}"
STATE_FILE="${STATE_FILE:-$(pwd)/.state}"

out_dir() { local dir="$(pwd)/output"; mkdir -p "$dir"; printf '%s' "$dir"; }

save_response() {
  local name="$1" payload="$2" dir; dir="$(out_dir)"
  echo "$payload" | jq '.' > "$dir/${name}.json" 2>/dev/null || echo "$payload" > "$dir/${name}.json"
  echo "{\"ts\":\"$(date -u +%FT%TZ)\",\"name\":\"${name}\"}" >> "$dir/_history.jsonl"
}

gem_post() {
  curl -sS -X POST "$GEM_BASE_URL$1" \
    -H "Content-Type: application/json" \
    -H "x-goog-api-key: $GEMINI_API_KEY" \
    -H "Api-Revision: $GEM_API_REVISION" \
    -d "$2"
}

gem_get() {
  curl -sS -X GET "$GEM_BASE_URL$1" \
    -H "x-goog-api-key: $GEMINI_API_KEY" \
    -H "Api-Revision: $GEM_API_REVISION"
}

gem_delete() {
  curl -sS -X DELETE "$GEM_BASE_URL$1" \
    -H "x-goog-api-key: $GEMINI_API_KEY" \
    -H "Api-Revision: $GEM_API_REVISION"
}

state_set() {
  touch "$STATE_FILE"
  if grep -q "^${1}=" "$STATE_FILE" 2>/dev/null; then
    sed -i.bak "s|^${1}=.*|${1}=${2}|" "$STATE_FILE" && rm -f "${STATE_FILE}.bak"
  else
    echo "${1}=${2}" >> "$STATE_FILE"
  fi
}

state_get() {
  [[ -f "$STATE_FILE" ]] || return 1
  grep "^${1}=" "$STATE_FILE" | tail -1 | cut -d= -f2-
}

# Extrait le texte final d'une Interaction (gère le bug `output_text` null en sync).
final_text() {
  echo "$1" | jq -r '
    if (.output_text // "") != "" then .output_text
    else
      ((.steps // []) | map(select(.type == "model_output")) | last) as $m
      | ($m.content // []) | map(select(.type? == "text") | .text) | join("\n")
    end
  '
}
```

> ⚠️ **bash 3.2 sur macOS** : évite `printf '%(...)T'` (feature bash 4.2+), utilise `date +%H:%M:%S` à la place.

## Smoke test (gratuit)

```bash
source ./_common/lib.sh
gem_get "/models?pageSize=5" | jq '{count: (.models|length), names: [.models[].name][:3]}'
```

Output attendu :
```json
{"count": 5, "names": ["models/gemini-2.5-flash", "models/gemini-2.5-pro", ...]}
```

## Premier `POST /interactions` (Antigravity sync)

```bash
source ./_common/lib.sh
body='{
  "agent": "antigravity-preview-05-2026",
  "input": [{"type":"text","text":"Write a Python script that generates the first 20 Fibonacci numbers and saves them to fibonacci.txt. Then read the file and print its contents."}],
  "environment": {"type":"remote"}
}'

response=$(gem_post "/interactions" "$body")
save_response "create" "$response"
final_text "$response"
```

Latence observée : **~20 s**. Pas de `background: true` — Antigravity le refuse (400).

## Shape de la réponse synchrone

```jsonc
{
  "id": "v1_Chd...",
  "environment_id": "c6abeaf5-...",
  "status": "completed",
  "agent": "antigravity-preview-05-2026",
  "object": "interaction",
  "service_tier": "standard",
  "output_text": null,        // ⚠️ TOUJOURS null en sync — voir final_text()
  "steps": [
    {"type": "thought", ...},
    {"type": "function_call", "name": "write_file", "arguments": {...}},
    {"type": "function_result", ...},
    {"type": "code_execution_call", "arguments": {"code": "...", "language": "bash"}},
    {"type": "code_execution_result", "result": "..."},
    {"type": "function_call", "name": "read_file", ...},
    {"type": "function_result", ...},
    {"type": "model_output", "content": [{"type": "text", "text": "..."}]}
  ],
  "usage": {
    "total_tokens": 15331,
    "total_input_tokens": 13757,    // big — system prompt Antigravity est gros
    "total_output_tokens": 506,
    "total_thought_tokens": 1068,
    "total_tool_use_tokens": 0,
    "total_cached_tokens": 0         // 0 en sync (vs ~30% en Deep Research)
  }
}
```

## Récupérer le snapshot du sandbox

```bash
env_id=$(state_get ENVIRONMENT_ID)
curl -sSL -o snapshot.tar \
  -H "x-goog-api-key: $GEMINI_API_KEY" -H "Api-Revision: 2026-05-20" \
  "https://generativelanguage.googleapis.com/v1beta/files/environment-$env_id:download?alt=media"
tar -xf snapshot.tar
```

> ⚠️ Le snapshot contient **tout** le filesystem modifié, pas juste `/workspace`. Après un `pip install`, ça peut faire ~90 MB et **le tar peut être incohérent** (hardlinks vers .pyc temporaires). Préférer extraction sélective : `tar -xf snapshot.tar ./workspace/` .

Direction [`03-concepts.md`](03-concepts.md).
