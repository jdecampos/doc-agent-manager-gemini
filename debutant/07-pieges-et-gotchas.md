# 7. Pièges et gotchas (à lire avant de coder)

Tout ce qu'on a appris **à la dure** sur cette API. Lis-le, ça t'évitera des heures de debug.

## Piège #1 — `output_text` est TOUJOURS `null` en mode sync

Le champ le plus "naturel" du payload ne marche pas.

```bash
# ❌ Marche pas en sync Antigravity
echo "$response" | jq -r '.output_text'   # → null

# ✅ Marche
echo "$response" | jq -r '
  ((.steps // []) | map(select(.type == "model_output")) | last)
  | (.content // []) | map(select(.type? == "text") | .text) | join("\n")
'
```

C'est pour ça que tous les scripts utilisent le helper `final_text` du `_common/lib.sh`.

## Piège #2 — Antigravity refuse `background: true`, Deep Research l'exige

| Agent | `background: true` | `background: false`/absent |
|---|---|---|
| Antigravity | ❌ 400 | ✅ OK (mode sync) |
| Deep Research | ✅ OK (mode async) | ❌ 400 |

Pas de compromis : chaque agent **impose** son mode.

## Piège #3 — `/workspace` n'existe pas par défaut

Si tu fais `write_file({path: "/workspace/foo.txt"})` sur un sandbox neuf, le tool peut échouer parce que `/workspace` n'est pas un répertoire monté. L'agent doit faire `mkdir -p /workspace` d'abord.

C'est une **convention**, pas un mount. Tous les autres répertoires Linux standards existent (`/tmp`, `/etc`, `/usr/local`, etc.).

## Piège #4 — Le typage `environment` change selon l'intention

Le même champ accepte 3 types JSON différents :

| Forme | Effet |
|---|---|
| `"remote"` (string) | sandbox neuf anonyme |
| `"env_<uuid>"` (string) | **réutilise** un sandbox existant |
| `{"type":"remote", ...}` (objet) | sandbox neuf avec sources |

**Asymétrie surprenante** : reuse = string, create = objet. Pas de flag `reuse: true`.

## Piège #5 — `target` ne peut JAMAIS être `/`

```jsonc
// ❌ 400
"sources": [{"type": "inline", "target": "/", "content": "..."}]

// ✅ OK — toujours un sous-répertoire
"sources": [{"type": "inline", "target": "/workspace/foo.md", "content": "..."}]
```

## Piège #6 — Pas de generation knobs (temperature, top_p, etc.)

Les paramètres habituels des LLMs sont **refusés** par les agents managés :

```jsonc
// ❌ TOUT ça donne 400 sur Antigravity
"temperature": 0.7
"top_p": 0.9
"top_k": 40
"stop_sequences": ["\\n\\n"]
"max_output_tokens": 1000
```

Google ne te laisse pas tuner — l'agent est "managé".

## Piège #7 — Le snapshot tar peut être incohérent après `pip install`

Quand l'agent fait `pip install <paquet>`, pip crée des **hardlinks vers des `.pyc` temporaires** qui sont parfois supprimés avant la capture du snapshot. Résultat : `tar -xf` plante en plein milieu :

```
tar: ./usr/local/lib/.../__init__.cpython-312.pyc.139612161835056: Hard-link target does not exist
```

**Solution** : extraction sélective, ne prendre que `/workspace/` :

```bash
tar -xf snapshot.tar ./workspace/ 2>/dev/null || true
```

## Piège #8 — POST et GET retournent des shapes légèrement différentes

Deux champs sont présents au POST mais **disparaissent** au GET :

- `service_tier: "standard"` → présent seulement au POST
- `code_execution_call.arguments.language: "bash"` → présent seulement au POST

Si tu veux un audit/replay fidèle, **garde le POST original**, ne te repose pas sur le GET.

## Piège #9 — `final_text` perd les images en Deep Research

Le helper `final_text` extrait uniquement les `content[].text` du dernier `model_output`. Mais Deep Research peut produire **plusieurs `model_output` distincts**, dont certains contiennent des **images** (PNG base64).

Tu rateras donc les images si tu ne lis que `final_text`. Pour récupérer les images, il faut parser **chaque** `step.type == "model_output"` et inspecter ses `content[]` :

```python
import json, base64
data = json.load(open('response.json'))
for i, step in enumerate(data['steps']):
    if step.get('type') != 'model_output': continue
    for c in step.get('content', []):
        if c.get('type') == 'image':
            png = base64.b64decode(c['data'])
            open(f'image_{i}.png', 'wb').write(png)
```

## Piège #10 — Bash 3.2 sur macOS

macOS livre **bash 3.2** par défaut depuis 15 ans (raisons de licence GPL3). Beaucoup de features bash 4+ ne marchent **pas** :

| Feature bash 4+ | Workaround bash 3.2 |
|---|---|
| `printf '%(%H:%M:%S)T' -1` | `ts=$(date +%H:%M:%S); printf '%s' "$ts"` |
| `declare -A` (assoc arrays) | éviter, utiliser des fichiers |
| `mapfile` / `readarray` | `while IFS= read -r line; do ...; done < file` |
| `${var,,}` (case conversion) | `tr '[A-Z]' '[a-z]'` |

## Piège #11 — Variable `status` réservée en zsh

zsh (le shell par défaut macOS) a `$status` comme variable **read-only** (équivalent de `$?` en bash). Si tu écris un parser shell inline qui fait `status=$(...)`, ça plante.

**Workaround** : renomme tes variables (`st`, `state`, `current_status`, etc.).

## Piège #12 — `curl -N` obligatoire pour SSE

Sans `-N`, curl bufferise sa sortie et tu ne reçois les events qu'à la **fin** — pas en live. **Toujours** `-N` pour du streaming SSE.

## Piège #13 — Deep Research n'expose pas ses recherches web

Quand tu lis les `steps` d'une interaction Deep Research, tu ne verras que :
- `user_input`
- `thought` (peut-être plusieurs)
- `model_output` (peut-être plusieurs)

**Aucun `web_search_call` exposé**, alors que l'agent fait pourtant 50+ recherches. Elles sont **encapsulées en interne**. Le coût apparaît seulement dans `usage.total_tool_use_tokens` (200k+ tokens).

## Piège #14 — `previous_interaction_id` invalide donne 400

Si tu passes un id d'interaction qui n'existe plus (purgé par Google) ou que tu inventes, l'API retourne **400 Bad Request**. Vérifie via `GET /interactions/{id}` avant.

## Piège #15 — Variabilité de Deep Research

Même prompt, deux runs Deep Research peuvent produire des rapports de tailles **très différentes** (32 KB vs 54 KB observés sur le même prompt). C'est non-déterministe — ne pas écrire de tests qui supposent une longueur précise.

## Piège #16 — `output_text` est aussi `null` en Deep Research

Contrairement à ce que laisse parfois penser la doc, `output_text` reste **null** même en mode async (Deep Research). Le helper `final_text` qui retombe sur `steps[-1].content[].text` reste indispensable.
