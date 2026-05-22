# 7. Gotchas observés

Liste exhaustive des pièges rencontrés sur 8 cas d'usage testés.

## API shape

1. **`output_text: null` toujours** en sync Antigravity (vrai aussi pour DR async observé). Helper d'extraction obligatoire :
   ```jq
   ((.steps // []) | map(select(.type == "model_output")) | last)
   | (.content // []) | map(select(.type? == "text") | .text) | join("\n")
   ```

2. **Drift POST/GET systématique** :
   - `service_tier: "standard"` → POST only
   - `code_execution_call.arguments.language: "bash"` → POST only (drop au GET sur **chaque** code_execution)
   - Pour replay fidèle : archiver le POST original

3. **`base_agent: null` dans la projection `/agents` list**, présent dans `/agents/{id}` détail.

4. **`environment.environment_id: null` pour Deep Research** (DR n'utilise pas de sandbox filesystem utile).

## Modes d'exécution

5. **`background: true` interdit sur Antigravity** (400), **obligatoire sur Deep Research** (400 sinon).

6. **`temperature, top_p, top_k, stop_sequences, max_output_tokens`** → tous 400 sur agents managés. Pas de generation knobs.

7. **Pas de structured output** sur les agents managés (preview limitation).

8. **`stream: true` avec `background: true`** est accepté sur Deep Research (testé OK). Format SSE typé.

## Environnement

9. **`/workspace` n'est PAS un mount par défaut**. Convention applicative. Faire `mkdir -p /workspace` explicite.

10. **`target: "/"` interdit dans sources** → 400. Toujours sous-répertoire.

11. **Typage asymétrique du champ `environment`** :
    - string `"remote"` → fresh anonymous
    - string `"<env_uuid>"` → **REUSE**
    - object `{"type":"remote",...}` → fresh with config

12. **Sandbox = Ubuntu root, gVisor sur GKE**. Préinstallé : `python3, node, curl, git, tree`. Absent : `matplotlib, pandas, …` (mais `pip install --break-system-packages` OK, PEP 668).

13. **Sandbox lifecycle** : 15 min idle → snapshot, 7j → suppression. `previous_interaction_id` ou `environment_id` d'un sandbox purgé → 400.

## Snapshot tar

14. **Snapshot = filesystem entier modifié, pas juste `/workspace`**. Post-`pip install`, peut faire 90+ MB (deps dans `/usr/local/lib/python3.12/`).

15. **Snapshot incohérent après `pip install`** : hardlinks vers `.pyc` temporaires créés/supprimés par pip pendant la capture. `tar -xf` plante. Workaround : extraction sélective `tar -xf snap.tar ./workspace/ 2>/dev/null`.

16. **Permissions UNIX aplaties à `0/0`** (root) dans le tar — pas de préservation des UIDs.

## Deep Research

17. **Recherches web non exposées** dans `steps[]`. Seuls `user_input`, `thought`, `model_output` visibles publiquement. Coût des recherches dans `usage.total_tool_use_tokens` (souvent 200k+).

18. **3 sous-types de `step.delta`** :
    - `thought_summary` : `.delta.content.text`
    - `thought_signature` : `.delta.signature` (hash crypto, souvent vide en preview)
    - `text` : `.delta.content.text` (chunks du model_output)
    - `text_annotation_delta` : 1 seul event pour ~N citations (pas streamé token par token)
    - `image` : `.delta.data` base64 PNG, jusqu'à ~1 MB par event

19. **`text` ne stream pas token par token** : ~3 deltas pour ~30k chars de rapport. Batching agressif côté serveur.

20. **Multiple `model_output` steps post-completion** : si le rapport contient des images, GET retourne `steps[]` avec plusieurs `model_output` (text-only, image+text, image+text...). `final_text` qui prend juste le dernier rate du contenu.

21. **Variabilité non-déterministe** : même prompt → ±50% de longueur de rapport entre runs (32 KB vs 54 KB observés).

22. **URLs sources proxifiées** via `vertexaisearch.cloud.google.com/grounding-api-redirect/...`.

## Multi-tour

23. **Compaction de contexte** observée : T2 utilise moins d'input tokens que T1 malgré historique cumulé. Side effect : `total_cached_tokens: 0` en sync Antigravity (cache pas exploité), ~30% en DR.

24. **`previous_interaction_id` est une string**, pas un objet.

## Agents persistés

25. **`base_agent` ne peut être que `antigravity-preview-05-2026`** (les DR pas customisables).

26. **Pas de versioning** : `POST /agents` avec id existant → 409 Conflict. Update = DELETE + CREATE.

27. **Pas de timestamps** sur les agents (`created_at`, `updated_at` absents).

28. **`DELETE /agents/{id}` renvoie body vide** (convention REST, normal).

29. **`system_instruction` et contenu d'`AGENTS.md` visibles via GET** — pas d'endroit pour secrets.

30. **`base_environment` forké à chaque invoke** : nouvel `environment_id` à chaque appel.

31. **`AGENTS.md` auto-loaded au démarrage, `SKILL.md` lazy-loaded via `read_file` actif**. Confirmé : à l'invoke d'un agent custom, pas de `read_file(.agents/AGENTS.md)` dans les steps, mais directives présentes dans le contexte initial du `thought`.

## Environnement local (macOS)

32. **Bash 3.2 par défaut macOS** : pas de `printf '%(...)T'` (bash 4.2+ feature). Utiliser `date +%H:%M:%S` capturé. Pas de `declare -A`, `mapfile`, `${var,,}`.

33. **zsh est le shell utilisateur par défaut macOS** (depuis Catalina). Inline commands via tooling → zsh. **`status` est readonly en zsh** (équivalent `$?`). Renommer en `st` ou autre.

34. **`_common/lib.sh` utilise `BASH_SOURCE`** (bash-only). Source depuis zsh → erreur. Wrap : `bash -c 'source lib.sh && ...'`.

35. **Glob nul en zsh fail par défaut** : `ls output/*.md` plante si aucun match. Préfixer `setopt -s null_glob` ou guard avec `[ -f file ] &&`.

36. **`curl -N` obligatoire pour SSE** (no output buffering, sinon pas de live).
