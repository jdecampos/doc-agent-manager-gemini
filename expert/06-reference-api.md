# 6. Référence API

```
BASE       = https://generativelanguage.googleapis.com/v1beta
HEADERS    = x-goog-api-key + Api-Revision: 2026-05-20 (sur tous endpoints sauf /models)
```

## Endpoints

| Verb | Path | Notes |
|---|---|---|
| GET | `/models[?pageSize=N]` | gratuit, smoke test |
| POST | `/interactions` | sync ou async selon `background` |
| GET | `/interactions/{id}` | replay/poll |
| POST | `/agents` | persona persistée |
| GET | `/agents` | list (projection partielle) |
| GET | `/agents/{id}` | détail complet |
| DELETE | `/agents/{id}` | body vide en retour |
| GET | `/files/environment-{env_id}:download?alt=media` | snapshot tar du sandbox |

## `POST /interactions` body

```jsonc
{
  "agent": "antigravity-preview-05-2026|deep-research-preview-04-2026|<saved_id>",
  "input": [{"type":"text","text":"..."}],
  "environment": "remote" | "<env_uuid>" | {"type":"remote", "sources":[...], "network":{...}},
  "previous_interaction_id": "...",     // optionnel
  "system_instruction": "...",           // optionnel, surcharge l'agent
  "background": true,                    // requis pour DR, refusé pour Antigravity
  "stream": true,                        // active SSE, suppose background:true
  "agent_config": {"type":"deep-research", "thinking_summaries":"auto"}
}
```

### Refus 400 explicites

- `background:true` + agent Antigravity
- `background` absent ou `false` + agent Deep Research
- `temperature|top_p|top_k|stop_sequences|max_output_tokens` — agents managés refusent les knobs LLM
- `target:"/"` dans une source
- Source `inline` > 1 MB
- Sources `inline` totales > 2 MB
- Source `repository` > 500 MB
- Source `gcs` > 2 GB

## `environment.sources[]`

```jsonc
{"type":"inline",     "target":"<path-sub-root>",  "content":"<string>"}
{"type":"repository", "source":"<git-url>",        "target":"<path>", "auth_via_network_allowlist?":true}
{"type":"gcs",        "source":"gs://<bucket>/...", "target":"<path>"}
```

## `environment.network` (optionnel)

```jsonc
{
  "allowlist": [
    {"domain": "github.com", "transform": {"authorization": "Basic <b64>"}},
    {"domain": "*"}  // catch-all OBLIGATOIRE si allowlist sinon deny-by-default
  ]
}
```

Credentials du `transform` injectés via proxy, jamais exposés au sandbox.

## Shape réponse (Interaction)

```jsonc
// Champs présents au POST sync, omis au GET ultérieur
{
  "service_tier": "standard",                    // ⚠️ drop au GET
  "steps[].arguments.language": "bash"           // ⚠️ drop au GET sur code_execution_call
}

// Champs présents quand le job est terminé
{
  "id": "v1_Chd...",
  "object": "interaction",
  "agent": "...",
  "environment_id": "<uuid>",                    // null pour DR (pas d'env utile)
  "status": "completed | in_progress | failed | cancelled",
  "output_text": null,                           // ⚠️ TOUJOURS null en sync, null aussi observé en DR
  "steps": [...],
  "usage": {
    "total_tokens": <int>,
    "total_input_tokens": <int>,
    "input_tokens_by_modality": [{"modality":"text|image", "tokens":<int>}],
    "total_output_tokens": <int>,
    "output_tokens_by_modality": [...],
    "total_thought_tokens": <int>,
    "total_tool_use_tokens": <int>,       // 0 en sync, peut être 200k+ en DR (recherches web)
    "total_cached_tokens": <int>           // 0 en sync, ~30% du contexte en DR
  }
}
```

## Step types

| `type` | Émetteur | Champs |
|---|---|---|
| `user_input` | DR seulement | `content:[{text}]` |
| `thought` | reasoning | `summary[].text` ou `content[].text` |
| `function_call` | tool use nommé | `id, name, arguments` |
| `function_result` | retour tool | `call_id, is_error, result` |
| `code_execution_call` | shell/python | `id, arguments.{code, language?}` |
| `code_execution_result` | retour shell | `call_id, is_error, result` (stdout+stderr) |
| `model_output` | output final | `content:[{type:"text"|"image", text?, mime_type?, data?}]` |

## SSE events (mode stream)

```
event: <interaction.created|interaction.status_update|interaction.completed|step.start|step.delta|step.stop>
data: {<payload>}
                  ← blank line = event separator
```

Payloads SSE :
```jsonc
// interaction.created
{"interaction": {"id", "status", "object", "agent"}, "event_type": "interaction.created"}
// interaction.status_update
{"interaction_id", "status", "event_type"}
// step.start / step.stop
{"index", "step": {"type"}, "event_type"}
// step.delta — varies by delta.type
{"index", "delta": {"type": "thought_summary|thought_signature|text|text_annotation_delta|image",
                     "content"?: {"text"|"query"|"url"},
                     "signature"?: "...",
                     "data"?: "<base64>", "mime_type"?: "image/png"},
 "event_type": "step.delta"}
```

## `POST /agents` body

```jsonc
{
  "id": "<human-readable, unique-per-project>",
  "base_agent": "antigravity-preview-05-2026",   // seul base supporté pour custom agents
  "description": "...",
  "system_instruction": "...",
  "base_environment": {"type":"remote", "sources":[...]}
}
```

## `GET /agents` projection

```json
{"agents": [{"id", "base_agent": null, "description"}]}
```

`base_agent: null` dans la liste (projection partielle). `GET /agents/{id}` retourne tous les champs.

## Erreurs

| Code | Sens | Causes |
|---|---|---|
| 400 | Bad Request | knobs refusés, body invalide, contraintes de mode/source |
| 401 | Unauthorized | clé absente/révoquée |
| 403 | Forbidden | preview pas activée pour la clé |
| 404 | Not Found | id inexistant |
| 409 | Conflict | `POST /agents` avec id pris |
| 429 | Quota | rate limits |

## Limites preview

- 1000 agents/projet
- Compaction contexte ~135k tokens
- Sandbox idle 15min → snapshot, 7 jours → suppression
- Pas de structured output, pas de generation knobs
