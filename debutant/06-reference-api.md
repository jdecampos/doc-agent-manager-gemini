# 6. Référence API

## Constantes globales

```
Base URL : https://generativelanguage.googleapis.com/v1beta
Auth     : x-goog-api-key: <ta-clé-AIza...>
Header   : Api-Revision: 2026-05-20
```

Tu dois envoyer `x-goog-api-key` et `Api-Revision` sur **tous** les appels (sauf `/models`).

## Liste des endpoints

| Méthode | Path | But |
|---|---|---|
| `GET` | `/models` | Lister les modèles (gratuit, smoke test) |
| `POST` | `/interactions` | Créer une interaction (sync ou async selon `background`) |
| `GET` | `/interactions/{id}` | Lire une interaction (polling, audit, replay) |
| `POST` | `/agents` | Créer un agent managé persisté |
| `GET` | `/agents` | Lister tes agents persistés |
| `GET` | `/agents/{id}` | Détails d'un agent |
| `DELETE` | `/agents/{id}` | Supprimer un agent |
| `GET` | `/files/environment-{env_id}:download?alt=media` | Télécharger le snapshot tar du sandbox |

## `POST /interactions` — Le body en détail

```jsonc
{
  // Obligatoire
  "agent": "antigravity-preview-05-2026",   // ID de l'agent (base ou persisté)
  "input": [
    {"type": "text", "text": "Ton prompt utilisateur"}
  ],

  // Au choix : objet OU string
  "environment": {"type": "remote"},        // Sandbox neuf
  // OU
  "environment": "remote",                  // Sandbox neuf anonyme
  // OU
  "environment": "<env_uuid>",              // Réutilise un sandbox existant
  // OU
  "environment": {
    "type": "remote",
    "sources": [
      {"type": "inline", "target": ".agents/AGENTS.md", "content": "..."},
      {"type": "repository", "source": "https://github.com/...", "target": "/workspace/repo"},
      {"type": "gcs", "source": "gs://bucket/path/", "target": "/workspace/data"}
    ],
    "network": {
      "allowlist": [{"domain": "example.com"}, {"domain": "*"}]
    }
  },

  // Optionnels
  "previous_interaction_id": "v1_Chd...",   // Pour multi-tour
  "system_instruction": "Override de l'agent...",
  "background": true,                       // OBLIGATOIRE pour Deep Research, INTERDIT pour Antigravity
  "stream": true,                           // Active SSE (utilisable seulement avec background:true)
  "agent_config": {                         // Specific à certains agents
    "type": "deep-research",
    "thinking_summaries": "auto"
  }
}
```

## `POST /interactions` — Shape de la réponse

### En mode synchrone (Antigravity)

```jsonc
{
  "id": "v1_Chd...",
  "environment_id": "<uuid>",
  "agent": "antigravity-preview-05-2026",
  "object": "interaction",
  "status": "completed",          // toujours completed quand sync rend la main
  "service_tier": "standard",      // ⚠️ DISPARAÎT au GET ultérieur
  "output_text": null,             // ⚠️ TOUJOURS null en sync (extraire depuis steps)
  "steps": [...],
  "usage": {...}
}
```

### En mode asynchrone (Deep Research)

Au POST initial — juste un stub :

```json
{
  "id": "v1_Chd...",
  "agent": "deep-research-preview-04-2026",
  "object": "interaction",
  "status": "in_progress",
  "created": "...",
  "updated": "..."
}
```

(Pas d'`environment_id`, pas de `steps`, pas d'`usage` à ce stade — ça se remplira au fil du job.)

## `GET /interactions/{id}` — Shape complète

```jsonc
{
  "id": "v1_Chd...",
  "agent": "...",
  "environment_id": "...",       // peut être null pour Deep Research
  "object": "interaction",
  "status": "completed",         // ou "in_progress", "failed", "cancelled"
  "steps": [
    {"type": "user_input", ...},
    {"type": "thought", ...},
    {"type": "function_call", "name": "write_file", "arguments": {...}},
    {"type": "function_result", "is_error": false, "result": [...]},
    {"type": "code_execution_call", "arguments": {"code": "..."}},  // ⚠️ "language" disparaît vs POST
    {"type": "code_execution_result", "is_error": false, "result": "..."},
    {"type": "model_output", "content": [{"type": "text", "text": "..."}]}
  ],
  "usage": {
    "total_tokens": 15331,
    "total_input_tokens": 13757,
    "input_tokens_by_modality": [{"modality": "text", "tokens": 13757}],
    "total_output_tokens": 506,
    "output_tokens_by_modality": [{"modality": "text", "tokens": 506}],
    "total_thought_tokens": 1068,
    "total_tool_use_tokens": 0,
    "total_cached_tokens": 0
  }
}
```

## `POST /agents` — Body

```jsonc
{
  "id": "mon-agent-id",                     // human-readable, choisi par toi
  "base_agent": "antigravity-preview-05-2026", // pour l'instant, seul agent compatible
  "description": "Description courte",
  "system_instruction": "Tu es un expert en X...",
  "base_environment": {
    "type": "remote",
    "sources": [
      {"type": "inline", "target": ".agents/AGENTS.md", "content": "..."}
    ]
  }
}
```

## `GET /agents` — Réponse

```json
{
  "agents": [
    {"id": "mon-agent", "base_agent": null, "description": "..."}
  ]
}
```

(⚠️ `base_agent: null` est dans la projection liste, mais le détail individuel le contient.)

## Codes d'erreur courants

| Code | Sens | Causes typiques |
|---|---|---|
| 400 | Bad Request | `background:true` sur Antigravity / absent sur Deep Research, `target:"/"`, `temperature` passé, body mal formé |
| 401 | Unauthorized | Clé API absente ou invalide |
| 403 | Forbidden | Clé valide mais sans accès Managed Agents (preview pas activée) |
| 404 | Not Found | ID d'interaction/agent qui n'existe pas |
| 409 | Conflict | `POST /agents` avec un ID déjà pris |
| 429 | Too Many Requests | Quotas dépassés |

## Outils internes utilisés par les agents

L'agent Antigravity utilise différents outils (`function_call`) :

| `name` | Arguments | Effet |
|---|---|---|
| `write_file` | `{path, content}` | Crée/écrit un fichier dans le sandbox |
| `read_file` | `{path}` | Lit un fichier |
| `list_files` | `{path}` | `ls` style |
| (autres) | | Plus à découvrir |

Et **`code_execution_call`** — un shell générique (bash/python) :

```jsonc
{
  "type": "code_execution_call",
  "arguments": {
    "code": "python3 script.py",
    "language": "bash"   // ⚠️ disparaît au GET
  }
}
```
