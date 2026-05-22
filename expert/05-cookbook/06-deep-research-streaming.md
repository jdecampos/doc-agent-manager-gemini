# Recette 6 — Deep Research SSE streaming

```bash
body='{
  "agent":"deep-research-preview-04-2026",
  "input":[{"type":"text","text":"<prompt>"}],
  "background": true,
  "stream": true,
  "agent_config":{"type":"deep-research", "thinking_summaries":"auto"}
}'

curl -N -sS -X POST "$GEM_BASE_URL/interactions" \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Api-Revision: $GEM_API_REVISION" \
  -d "$body" \
| tee output/events.log \
| while IFS= read -r line; do
    [[ "$line" == data:* ]] || continue
    payload="${line#data: }"
    [[ -z "$payload" || "$payload" == "[DONE]" ]] && continue
    id=$(jq -r '.interaction.id // .interaction_id // .id // empty' <<<"$payload" 2>/dev/null)
    [[ -n "$id" && -z "$(state_get INTERACTION_ID 2>/dev/null)" ]] && state_set INTERACTION_ID "$id"
    # ... custom parsing ...
  done
```

## Vocabulaire SSE complet

```
event: <event_type>
data: {<json>}
                    ← ligne vide = séparateur d'event
```

| event_type | data shape |
|---|---|
| `interaction.created` | `{interaction:{id, status, object, agent}, event_type}` |
| `interaction.status_update` | `{interaction_id, status, event_type}` |
| `interaction.completed` | `{interaction_id, status:"completed", event_type}` |
| `step.start` | `{index, step:{type}, event_type}` |
| `step.delta` | `{index, delta:{type, content?, signature?, data?, mime_type?}, event_type}` |
| `step.stop` | `{index, event_type}` |

## Sous-types `delta.type`

| Type | Champ payload | Contenu |
|---|---|---|
| `thought_summary` | `.delta.content.text` | chain-of-thought résumé |
| `thought_signature` | `.delta.signature` | hash crypto (souvent vide en preview) |
| `text` | `.delta.content.text` | chunks du `model_output` text |
| `text_annotation_delta` | `.delta.???` | citations en bloc (1 seul event pour ~N citations) |
| `image` | `.delta.data` (base64), `.delta.mime_type` (`image/png`) | PNG embedded, jusqu'à ~1 MB par event |

## Volumes observés

| Mesure | Valeur |
|---|---|
| Events SSE totaux | ~33 (pour 1 run typique) |
| Bursts | 3-5 events groupés toutes les 15-45s pendant thought ; plus serrés en fin |
| Taille payload max | ~1 MB (event `step.delta/image`) |
| events.log total | ~1.2 MB |

## Image decode

```python
import json, base64
for line in open('output/events.log'):
    if not line.startswith('data: '): continue
    try: ev = json.loads(line[6:])
    except: continue
    d = ev.get('delta', {})
    if d.get('type') == 'image':
        png = base64.b64decode(d['data'])
        open(f'image_{ev["index"]}.png', 'wb').write(png)
```

## Validation croisée stream vs GET

Après `interaction.completed`, `GET /interactions/{id}` retourne `.steps[]` agrégés. Les `step.delta/image` deviennent des `content[]` avec `type: "image"` sur les steps `model_output`. Les `step.delta/text` se consolident en un seul `content[].text`.

## Pièges environnement

- **bash 3.2 macOS** : `printf '%(...)T' -1` invalide → `ts=$(date +%H:%M:%S); printf '%s' "$ts"`
- **zsh inline** (Bash tool, Monitor) : `status` est readonly → renommer en `st`
- **curl -N obligatoire** : sans, buffering complet, pas de live
- **`_common/lib.sh` use BASH_SOURCE** → depuis zsh : `bash -c 'source lib.sh && ...'`
