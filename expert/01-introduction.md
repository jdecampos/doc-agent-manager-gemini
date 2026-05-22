# 1. Introduction

## Positionnement

Google **Gemini Managed Agents** = "agent harness fully managed" :
- Plane de contrôle : API REST (`/interactions`, `/agents`)
- Plane d'exécution : sandboxes Linux sur GKE, isolation via gVisor, provisionnés à la demande
- Un seul appel HTTP provisionne le sandbox, l'agent y travaille, te renvoie steps + résultat

Conceptuellement c'est l'équivalent end-to-end de E2B (sandboxes) + une boucle agentique (style OpenAI Assistants ou Inngest Agent Kit) + un modèle LLM (Gemini), packagé en une seule abstraction.

## Vs alternatives

| Solution | Isolation | Boucle agentique | LLM inclus | Vous gérez |
|---|---|---|---|---|
| **E2B** | Firecracker microVM | ❌ (SDK pour piloter) | ❌ | Agent loop + LLM choice |
| **Modal** | gVisor | ❌ | ❌ | Tout sauf l'infra |
| **Inngest Agent Kit** | délégué | ✅ durable | ❌ | Sandbox + LLM |
| **OpenAI Assistants + Code Interpreter** | sandbox Python managé | ✅ | ✅ (GPT-4) | rien, mais sandbox limité Python |
| **Gemini Managed Agents** | gVisor sur GKE | ✅ | ✅ (Gemini) | rien |

Coût de l'opacité : tu ne choisis ni la taille du sandbox, ni l'OS, ni le runtime. En contrepartie : zéro infra, latence de cold start invisible côté client.

## Sécurité

- Sandbox **chez Google**, isolé via gVisor
- Aucun accès au cluster hôte, aux secrets utilisateur, ou à d'autres tenants
- Credentials injectés via **proxy egress avec header transform** — jamais visibles dans le sandbox
- Réseau sortant : **illimité par défaut**, deny-by-default si tu spécifies `network.allowlist`
- Compaction de contexte automatique vers ~135k tokens

## Structure de l'API

```
Base URL : https://generativelanguage.googleapis.com/v1beta
Auth     : x-goog-api-key: $GEMINI_API_KEY
Versionning : Api-Revision: 2026-05-20 (header)

POST   /interactions                                 # créer interaction (sync/async selon background)
GET    /interactions/{id}                            # lire (polling DR, audit, replay)
POST   /agents                                       # créer agent managé persisté
GET    /agents | /agents/{id}                        # lister | détails
DELETE /agents/{id}                                  # supprimer
GET    /files/environment-{env_id}:download?alt=media # snapshot tar du sandbox
```

3 base agents disponibles côté Google :

| ID | Mode | Latence typique | Coût/run |
|---|---|---|---|
| `antigravity-preview-05-2026` | **sync** (refuse `background=true`) | 10s–2min | $0.05–0.30 |
| `deep-research-preview-04-2026` | **async** (exige `background=true`) | 5–15min | $1–3 |
| `deep-research-max-preview-04-2026` | async (plus exhaustif) | 10–20min | $3–7 |

## Limites notables (preview)

- 1 MB par fichier inline, 2 MB total par batch d'`environment.sources[]`
- 500 MB pour les sources de type `repository` (git clone)
- 2 GB pour les sources de type `gcs`
- Sandbox idle après 15 min → snapshot ; suppression après 7 jours d'inactivité
- Pas de generation knobs : `temperature`, `top_p`, `top_k`, `stop_sequences`, `max_output_tokens` retournent **400** sur Antigravity
- Pas de structured output
- 1000 agents managés max par projet GCP

## Comportement par défaut surprenant

- **Antigravity sync** : `output_text` top-level reste `null` même après `status=completed`. Le rapport est dans `steps[-1].content[]` (type `model_output`). Helper d'extraction quasi-obligatoire (voir [`02-quickstart.md`](02-quickstart.md)).
- **Deep Research** : encapsule ses recherches web dans des steps internes non exposés. Visible côté usage seulement via `total_tool_use_tokens`.
- **Le sandbox** : pas de `/workspace` par défaut — c'est une convention. Si tu veux y écrire, fais `mkdir -p /workspace`.

Détails et autres pièges → [`07-pieges-et-gotchas.md`](07-pieges-et-gotchas.md).

Direction [`02-quickstart.md`](02-quickstart.md).
