# Recette 5 — Deep Research async polling

```bash
body='{
  "agent":"deep-research-preview-04-2026",
  "input":[{"type":"text","text":"Compare en français les sandboxes IA 2026: Inngest, E2B, Modal, Antigravity. Tableau comparatif: pricing, limites (RAM/CPU/disque), durée de vie env, multi-turn, SDK. Recommandations par cas d`'`'`'usage."}],
  "background": true,
  "agent_config": {"type":"deep-research", "thinking_summaries":"auto"}
}'

# POST (instantané)
r=$(gem_post "/interactions" "$body")
id=$(echo "$r" | jq -r '.id')

# Poll
while true; do
  st=$(gem_get "/interactions/$id" | jq -r '.status')
  case "$st" in completed) break;; failed|cancelled) exit 1;; esac
  sleep 30
done

# Récup
gem_get "/interactions/$id" | tee output/get.json | (read; final_text "$(cat)")
```

## Shape de la réponse POST async (stub)

```json
{
  "id": "v1_Chd...",
  "agent": "deep-research-preview-04-2026",
  "object": "interaction",
  "status": "in_progress",
  "created": "2026-05-22T10:30:00Z",
  "updated": "2026-05-22T10:30:00Z"
}
```

Pas de `environment_id`, `steps`, `usage`, `service_tier` à ce stade — ils se remplissent au fil du job.

## Observations

| Métrique | Valeur observée |
|---|---|
| Latence | 5–6 min (parfois 10+) |
| `n_steps` finaux | 3 (`user_input`, `thought`, `model_output`) — recherches web invisibles |
| `total_tokens` | ~560k |
| `total_input_tokens` | ~261k |
| `total_cached_tokens` | ~72k (**28%** — Deep Research utilise le prompt caching ; Antigravity sync = 0%) |
| `total_tool_use_tokens` | ~257k (recherches web, comptabilisées mais pas exposées) |
| `total_thought_tokens` | ~20k |
| `total_output_tokens` | ~22k |
| Rapport | 100-250 lignes markdown, 30-60 KB, 40-60 citations, 30-50 sources URL listées |
| Variabilité | non-déterministe : même prompt → ±50% de longueur de rapport entre 2 runs |

## Annotations / citations

Les `[cite: N]` dans le rapport référencent une liste de sources à la fin (URLs proxifiées via `vertexaisearch.cloud.google.com/grounding-api-redirect/...`). Les sources URLs sont dans le `model_output.content[]` final, séparées du texte.

## Résilience

L'`id` persistant **suffit** pour reprendre. Crash client OK ; `gem_get "/interactions/$id"` à tout moment.

## Pièges

- `background:true` absent → 400 sur Deep Research
- Pas d'usage du `environment_id` pour Deep Research (sandbox vide, rien à download)
- `output_text` top-level **reste null** même pour DR (contrairement à ce que la doc Google laisse penser) — toujours utiliser `final_text` qui retombe sur `steps[-1].content[].text`
