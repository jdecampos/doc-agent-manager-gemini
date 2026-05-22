# Recette 6 — Deep Research en streaming (SSE)

## Objectif
Même tâche que recette 5, mais en **streaming Server-Sent Events** : tu vois l'agent travailler **en direct**, event par event, plutôt qu'attendre 5–15 min en pollant.

⚠️ **Coût ~1-3 USD par run** (comme la recette 5).

## Pourquoi streaming plutôt que polling ?

| Polling (recette 5) | Streaming (cette recette) |
|---|---|
| Tu vois la progression à granularité 30s | Tu vois chaque event en temps réel |
| Robuste si ta connexion coupe (relire via GET) | Si la connexion casse, tu rates les events après (mais peux retomber sur le polling) |
| Plus simple à coder | Plus complexe (parsing SSE) |
| Bon pour scripts batch | Bon pour UX, debug, démo |

## Le script `start_stream.sh`

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

dir="$(out_dir)"
events_log="$dir/events.log"
: > "$events_log"

body='{
  "agent": "deep-research-preview-04-2026",
  "input": [{"type":"text","text":"Compare en français les offres de sandboxes pour agents IA en 2026 : Inngest Agent Kit, E2B, Modal, et Google Antigravity Managed Agents. Inclure un tableau comparatif avec pricing, limites, durée de vie, multi-turn, SDK. Recommandation par cas d`'`'`'usage."}],
  "background": true,
  "stream": true,
  "agent_config": {"type":"deep-research", "thinking_summaries":"auto"}
}'

echo "→ POST /interactions (stream=true) — peut prendre 5–15 min"
echo "  Events bruts loggés dans : $events_log"

# curl -N : crucial — pas de buffering, sinon pas de live
curl -N -sS -X POST "$GEM_BASE_URL/interactions" \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Api-Revision: $GEM_API_REVISION" \
  -d "$body" \
| tee "$events_log" \
| while IFS= read -r line; do
    [[ "$line" == data:* ]] || continue
    payload="${line#data: }"
    [[ -z "$payload" || "$payload" == "[DONE]" ]] && continue

    # Extraction de l'id (3 schemas possibles selon event_type)
    id=$(echo "$payload" | jq -r '.interaction.id // .interaction_id // .id // empty' 2>/dev/null)
    if [[ -n "$id" && -z "$(state_get INTERACTION_ID 2>/dev/null)" ]]; then
      state_set INTERACTION_ID "$id"
      echo "  → INTERACTION_ID=$id"
    fi

    # Résumé de l'event
    etype=$(echo "$payload" | jq -r '.event_type // "?"' 2>/dev/null)
    sub=$(echo "$payload"   | jq -r '.step.type // empty' 2>/dev/null)
    st=$(echo "$payload"    | jq -r '.status // empty' 2>/dev/null)
    idx=$(echo "$payload"   | jq -r '.index // empty' 2>/dev/null)
    label="$etype"
    [[ -n "$sub" ]] && label="$etype/$sub"
    [[ -n "$idx" ]] && label="$label[$idx]"

    ts=$(date +%H:%M:%S)
    printf '[%s] %-40s status=%s\n' "$ts" "$label" "${st:-—}"
  done

echo "✅ Stream terminé"
```

## Lancement

```bash
chmod +x start_stream.sh
./start_stream.sh
```

Tu verras (au fur et à mesure) :

```
[10:37:13] interaction.created                       status=in_progress
[10:37:13] interaction.status_update                 status=in_progress
[10:37:13] step.start/thought[0]                     status=—
[10:37:13] step.delta[0]                             status=—
[10:37:59] step.delta[0]                             status=—
[10:38:15] step.delta[0]                             status=—
... (5 minutes plus tard)
[10:42:54] step.stop                                 status=—
[10:42:54] step.start/model_output[1]                status=—
[10:42:54] step.delta[1]                             status=—
[10:42:58] step.stop                                 status=—
[10:42:58] interaction.completed                     status=completed
```

## Le vocabulaire des events SSE

Format SSE classique : ligne `event:` + ligne `data: {json}` + ligne vide.

| `event_type` | Quand | Payload important |
|---|---|---|
| `interaction.created` | démarrage | `.interaction.id`, status |
| `interaction.status_update` | transitions d'état | `.status` |
| `step.start` | début d'un step | `.step.type`, `.index` |
| `step.delta` | chunk ajouté au step | `.delta.type`, `.delta.content.text` (texte) ou `.delta.data` (image base64) |
| `step.stop` | fin d'un step | `.index` |
| `interaction.completed` | terminé | `.status: completed` |

## Sous-types de `step.delta`

- `thought_summary` : texte du raisonnement
- `thought_signature` : hash crypto (pour audit)
- `text` : chunks du rapport
- `text_annotation_delta` : citations en bloc
- `image` : **PNG base64 embedded dans le stream** (jusqu'à ~1 MB par event !)

## Sauvegarder les images générées

```bash
python3 << 'EOF'
import json, base64
with open('output/events.log') as f:
    data = f.read()

idx = 0
for line in data.split('\n'):
    if not line.startswith('data: '): continue
    try: ev = json.loads(line[6:])
    except: continue
    if ev.get('delta', {}).get('type') == 'image':
        idx += 1
        png = base64.b64decode(ev['delta']['data'])
        with open(f'output/image_{idx}.png', 'wb') as f: f.write(png)
        print(f'image_{idx}.png : {len(png)} bytes')
EOF
```

## Pièges

- **`curl -N` obligatoire** : sans, pas de live.
- **bash 3.2 (macOS) ne supporte pas `printf '%(...)T'`** — utilise `date +%H:%M:%S` capturé dans une variable.
- **Variable `status` réservée en zsh** (lecture seule) — si tu codes un parser inline, renomme en `st`.
- **Les images font ~1 MB de base64 par event** — events.log gros (1+ MB).
- Si la connexion coupe, tu peux toujours **`GET /interactions/{id}`** pour récupérer l'état accumulé (le job tourne côté serveur indépendamment).
