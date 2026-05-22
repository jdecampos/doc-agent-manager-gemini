# Version expert

Référence dense pour devs déjà familiers avec les APIs REST, les agents LLM (tool use, sandboxes, contexte), et le shell.

Si tu cherches du hand-holding, va dans [`../debutant/`](../debutant/README.md). Ici on suppose acquis :
- HTTP, JSON, bash, jq
- Concepts LLM : tokens, context window, system prompt, tool calling
- L'écosystème agents (E2B, Modal, Inngest Agent Kit, etc.)

## Ce qu'il y a dedans

| # | Fichier | Contenu |
|---|---|---|
| 1 | [`01-introduction.md`](01-introduction.md) | Positionnement vs E2B/Modal/Inngest, security model, structure de l'API |
| 2 | [`02-quickstart.md`](02-quickstart.md) | Premier appel + helpers `lib.sh` + extraction du `final_text` |
| 3 | [`03-concepts.md`](03-concepts.md) | Agent / environment / interaction, AGENTS.md vs SKILL.md (auto vs lazy-load), shape des steps |
| 4 | [`04-modes-execution.md`](04-modes-execution.md) | sync (Antigravity) vs async polling (DR) vs SSE streaming (DR), matrices de choix |
| 5 | [`05-cookbook/`](05-cookbook/) | 7 recettes : hello world, multi-tour, AGENTS.md+SKILL.md, repo analysis, DR polling, DR streaming, agent persisté |
| 6 | [`06-reference-api.md`](06-reference-api.md) | Endpoints, body params, shapes réponses, drift POST/GET observé |
| 7 | [`07-pieges-et-gotchas.md`](07-pieges-et-gotchas.md) | `output_text` null en sync, `language` field qui drop au GET, snapshot tar incohérent post-`pip install`, etc. |
| 8 | [`08-couts-tokens-limites.md`](08-couts-tokens-limites.md) | Tokens par catégorie (input/output/tool_use/thought/cached), comportement du cache différentiel, limites sandbox |

## Conventions de cette doc

- Tous les exemples sont en **cURL + jq**. Pas de SDK.
- Les scripts shell sont copiables. Le helper canonique `_common/lib.sh` est défini dans [`02-quickstart.md`](02-quickstart.md).
- Headers requis sur **tous** les appels :
  ```
  x-goog-api-key: $GEMINI_API_KEY
  Api-Revision: 2026-05-20
  ```
- Base URL : `https://generativelanguage.googleapis.com/v1beta`

## TL;DR de l'API

```
POST   /v1beta/interactions                                 → créer une interaction (sync ou async selon background)
GET    /v1beta/interactions/{id}                            → lire (polling, audit)
POST   /v1beta/agents                                       → créer un agent managé (persona persistée)
GET    /v1beta/agents                                       → lister
GET    /v1beta/agents/{id}                                  → détails
DELETE /v1beta/agents/{id}                                  → supprimer
GET    /v1beta/files/environment-{env_id}:download?alt=media → snapshot tar du sandbox
```

3 agents de base :
- `antigravity-preview-05-2026` (général, sync uniquement, refuse `background=true`)
- `deep-research-preview-04-2026` (recherche structurée, async obligatoire, requiert `background=true`)
- `deep-research-max-preview-04-2026` (variante plus exhaustive)
