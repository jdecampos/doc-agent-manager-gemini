# 3. Concepts

## Le modèle de données

```
Interaction = Agent + Environment + Input → Steps → Output
              (id)    (id ou config)         (chain-of-thought public)
```

| Concept | Persistance | Identifiant |
|---|---|---|
| **Agent** | persistant (côté Google : base agents, ou ton id custom) | string (`antigravity-...` ou `mon-agent-id`) |
| **Environment** | éphémère (15min idle → snapshot ; 7j → suppression) | UUID |
| **Interaction** | permanente (replay possible via GET) | `v1_Chd...` (opaque) |

## Agents disponibles

3 base agents managés par Google :

| ID | Optimisé pour | Mode d'API |
|---|---|---|
| `antigravity-preview-05-2026` | Tâches courtes/moyennes : code, files, web, multi-step reasoning | sync (refuse `background=true`) |
| `deep-research-preview-04-2026` | Recherche web profonde + génération de rapport sourcé | async (exige `background=true`) |
| `deep-research-max-preview-04-2026` | Idem, plus exhaustif | async |

**Agents custom** : `POST /agents` permet de figer un agent persisté = `base_agent` + `system_instruction` + `base_environment.sources[]`. Voir [`05-cookbook/07-agent-persiste.md`](05-cookbook/07-agent-persiste.md).

## Environnement (sandbox)

Linux Ubuntu, root, isolé via gVisor sur GKE. Pré-installé : `python3`, `node`, `curl`, `git`, `tree`. **Absent par défaut** : matplotlib, paquets ML (mais `pip install --break-system-packages` fonctionne — PEP 668).

**`/workspace/` n'est pas un mount par défaut** — convention applicative. Faire `mkdir -p /workspace` avant d'écrire dedans.

### `environment.sources[]` — types

```jsonc
"sources": [
  {"type": "inline",     "target": ".agents/AGENTS.md", "content": "<text>"},
  {"type": "repository", "source": "https://github.com/...", "target": "/workspace/repo"},
  {"type": "gcs",        "source": "gs://bucket/path/",      "target": "/workspace/data"}
]
```

Contraintes :
- `target` **ne peut pas être `/`** (rejette en 400)
- Limites : 1 MB/fichier inline, 2 MB total inline, 500 MB repository, 2 GB GCS
- `repository` fait un **vrai `git clone`** (avec `.git/` accessible), pas un tarball

### Typage du champ `environment` à l'invocation

Trois formes acceptées :

| Forme | Sémantique |
|---|---|
| string `"remote"` | fresh sandbox, pas de sources |
| string `"env_<uuid>"` | **réutilise** un sandbox existant |
| objet `{"type":"remote", "sources":[...]}` | fresh sandbox avec sources montées |

C'est l'asymétrie de typage qui distingue reuse vs create. À noter.

## Step types

| Type | Émis par | Contenu |
|---|---|---|
| `user_input` | (Deep Research seulement) | le prompt initial |
| `thought` | reasoning | `summary[].text` ou `content[].text` — résumé du chain-of-thought |
| `function_call` | tool use nommé | `name`, `arguments` (`write_file`, `read_file`, `list_files`, etc.) |
| `function_result` | retour de tool | `is_error`, `result` |
| `code_execution_call` | shell/python générique | `arguments.code`, `arguments.language` (drop au GET, voir [`07-pieges`](07-pieges-et-gotchas.md)) |
| `code_execution_result` | retour shell | `result` (stdout/stderr fusionnés), `is_error` |
| `model_output` | rédaction réponse | `content[]` (text, image, …) |
| `step.start`, `step.stop`, `step.delta` | (SSE streaming seulement) | events de transition / append |

Le **texte final** = dernier `model_output` → `content[].text`. Helper `final_text()` ([`02-quickstart.md`](02-quickstart.md)).

## AGENTS.md vs SKILL.md (différence critique)

| Aspect | `AGENTS.md` | `SKILL.md` |
|---|---|---|
| Chemin canonique | `.agents/AGENTS.md` | `.agents/skills/<name>/SKILL.md` |
| Loading | **auto au démarrage** du sandbox | **lazy via `read_file` actif** par l'agent |
| Coût en tokens | toujours dans le contexte | seulement si l'agent décide de la charger |
| Scalabilité | une persona globale | dizaines/centaines de skills sans saturation |
| Frontmatter | non | oui (YAML : `name`, `description`) |

**Confirmation observée** : à l'étape custom agent, l'agent a fait un `read_file(/.agents/skills/quarterly-report/SKILL.md)` visible dans les steps, mais **aucun** `read_file` pour `AGENTS.md` — directive auto-injectée dans le contexte initial. Le `thought` cite littéralement *"Tu réponds toujours en français"* dans son premier paragraphe.

## Multi-turn = 2 axes orthogonaux

```
                 environment
                 ┌─ string env_uuid (REUSE)   ─ objet remote (NEW)
previous_id   ───┼──────────────────────────────────────────────
absent        ├─ rare cas reuse anonyme         interaction stateless
              │
présent       ├─ conversation + sandbox stable  conversation continue + sandbox fresh
```

Test concret (étape 02_multiturn) :
- T1 : env neuf + conv neuve → crée `/workspace/notes.txt`
- T2 : `previous_id` du T1 + `environment` = string env_uuid → l'agent lit le fichier **sans qu'on lui rappelle son nom** (mémoire conversationnelle prouvée)
- T3 : `previous_id` du T2 + env neuf objet → l'agent voit `/workspace` absent malgré la mémoire de la conversation (isolation sandbox prouvée)

## Compaction de contexte

Automatique vers ~135k tokens. Si tes interactions dépassent (notamment en Deep Research), le système compacte la conversation et tu perds une partie de l'historique fin.

Direction [`04-modes-execution.md`](04-modes-execution.md).
