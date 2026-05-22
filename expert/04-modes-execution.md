# 4. Modes d'exécution

3 modes. Le flag `background` dicte le mode ; chaque agent impose le sien.

| Mode | Body | Agent | Latence | Shape réponse POST |
|---|---|---|---|---|
| **Sync** | `background: false` (défaut) | Antigravity uniquement (`background: true` → 400) | 10s–2min | Réponse complète : steps + usage + output |
| **Async polling** | `background: true` | Deep Research uniquement (sans → 400) | 5–15min | Stub : `id, status, agent, created, updated`. Poll via GET. |
| **Async streaming SSE** | `background: true` + `stream: true` | Deep Research | 5–15min | Connexion HTTP gardée ouverte ; events typés en `text/event-stream` |

## Sync (Antigravity)

```bash
response=$(gem_post "/interactions" '{
  "agent": "antigravity-preview-05-2026",
  "input": [{"type":"text","text":"..."}],
  "environment": {"type":"remote"}
}')
final_text "$response"
```

## Async polling (Deep Research)

```bash
response=$(gem_post "/interactions" '{
  "agent": "deep-research-preview-04-2026",
  "input": [{"type":"text","text":"..."}],
  "background": true,
  "agent_config": {"type":"deep-research", "thinking_summaries":"auto"}
}')
id=$(echo "$response" | jq -r '.id')

# Poll
while true; do
  status=$(gem_get "/interactions/$id" | jq -r '.status')
  case "$status" in
    completed) break ;;
    failed|cancelled) exit 1 ;;
  esac
  sleep 30
done

final_text "$(gem_get "/interactions/$id")"
```

Cadence recommandée : **30s** (polling à 15s n'apporte rien — les steps server-side ne tournent pas à cette granularité). Garder l'`id` dans `.state` ; le polling peut reprendre depuis n'importe quel processus.

## Async streaming SSE

```bash
curl -N -sS -X POST "$GEM_BASE_URL/interactions" \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Api-Revision: $GEM_API_REVISION" \
  -d '{
    "agent": "deep-research-preview-04-2026",
    "input": [{"type":"text","text":"..."}],
    "background": true,
    "stream": true,
    "agent_config": {"type":"deep-research", "thinking_summaries":"auto"}
  }' \
  | tee events.log \
  | while IFS= read -r line; do
      [[ "$line" == data:* ]] || continue
      payload="${line#data: }"
      [[ -z "$payload" || "$payload" == "[DONE]" ]] && continue
      etype=$(echo "$payload" | jq -r '.event_type // "?"')
      # ... custom parsing ...
    done
```

> ⚠️ `curl -N` indispensable (no buffering).

### Vocabulaire des events SSE Deep Research

Format SSE classique : ligne `event:` + ligne `data: {json}` + ligne vide.

| `event_type` | Payload pertinent | Description |
|---|---|---|
| `interaction.created` | `.interaction.{id,status,agent}` | Sandbox/agent provisionnés |
| `interaction.status_update` | `.interaction_id, .status` | Transitions d'état |
| `interaction.completed` | `.interaction_id, .status: "completed"` | Marker de fin officiel |
| `step.start` | `.index, .step.type` | Début d'un step (e.g. `thought`, `model_output`) |
| `step.delta` | `.index, .delta.{type, content/signature/data, ...}` | Append de contenu au step en cours |
| `step.stop` | `.index` | Fin d'un step |

Sous-types observés de `.delta.type` :
- `thought_summary` (texte du chain-of-thought, `.delta.content.text`)
- `thought_signature` (hash crypto pour audit, `.delta.signature`, souvent vide en preview)
- `text` (chunk du `model_output`, `.delta.content.text`)
- `text_annotation_delta` (citations en bloc — 1 seul event pour ~N citations)
- `image` (PNG base64 embedded, `.delta.data` jusqu'à ~1 MB par event !)

**Cadence observée** : bursts de 3–5 deltas toutes les 15–45s pendant la phase thought, puis bursts plus serrés à la fin pour le model_output.

### Extraction d'ID depuis le stream

L'id apparaît sous 3 formes selon le type d'event :

```bash
jq -r '.interaction.id // .interaction_id // .id // empty'
```

### Bandes passantes typiques

Un run Deep Research streamé pèse ~**1.2 MB** en SSE total (le base64 des images représente l'écrasante majorité). Les events de contrôle font <800 bytes ; les events `step.delta/image` peuvent dépasser 900 KB chacun.

## Validation croisée stream vs GET

Après un run streamé, `GET /interactions/{id}` retourne l'interaction agrégée. Les `step.delta` y sont **consolidés en steps logiques** dans `.steps[]`. Possibles différences :
- Le GET peut splitter le `model_output[1]` en plusieurs steps (text-only + image+caption + image+caption) selon le `content[].type`
- Les `.image` parts du `content[]` contiennent les mêmes base64 que les events `step.delta/image` correspondants

## Résilience

Si le stream coupe en cours (proxy, timeout LB) :
- L'interaction reste vivante côté serveur
- Reprise possible via polling : `GET /interactions/{id}` à tout moment

Pattern recommandé pour prod : **streaming en best-effort + fallback polling automatique** si la connexion meurt avant `interaction.completed`.

Direction [`05-cookbook/`](05-cookbook/).
