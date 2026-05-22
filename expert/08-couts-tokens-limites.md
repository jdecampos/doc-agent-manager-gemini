# 8. Coûts, tokens, limites

Compute sandbox **gratuit (preview)**. Tu paies les tokens.

## Mesures observées (USD approximatifs)

| Workflow | total_tokens | total_input | total_output | total_tool_use | total_thought | total_cached | ~$ |
|---|---|---|---|---|---|---|---|
| Hello world Antigravity | 15 331 | 13 757 | 506 | 0 | 1 068 | 0 | 0.05 |
| Multi-turn T1 | 7 913 | 6 924 | — | — | — | 0 | 0.03 |
| Multi-turn T2 | 8 213 | 6 642 | — | — | — | 0 | 0.03 |
| Custom agent + matplotlib | ~40k | — | — | — | — | 0 | 0.15 |
| Spoon-Knife analysis | 19 892 | 18 698 | 298 | 0 | 896 | 0 | 0.07 |
| Deep Research polling | 559 746 | 261 202 | 21 649 | 256 998 | 19 897 | 71 680 (28%) | ~1.5 |
| Deep Research streaming | 697 914 | 365 848 | 31 759 | 273 408 | 26 899 | 114 688 (31%) | ~2.0 |
| Invoke saved agent | ~15k | — | — | — | — | 0 | 0.05 |

## Observations clés

- **System prompt Antigravity ≈ 13k input tokens** par appel, **incompressible**. Domine le coût pour les tâches simples.
- **DR `total_tool_use_tokens` ≈ `total_input_tokens`** : les recherches web invisibles coûtent autant que l'input visible.
- **Prompt caching actif seulement en DR** (~30% du contexte). Sync Antigravity = 0% cache. Possible piste d'optimisation côté Google.
- **DR multimodal** : `output_tokens_by_modality` distingue `text` (~21k) et `image` (~1.1k pour 2 PNG).

## Limites strictes (preview)

```
Sources inline      : 1 MB / fichier, 2 MB / batch
Sources repository  : 500 MB
Sources gcs         : 2 GB
Agents persistés    : 1000 / projet GCP
Compaction contexte : ~135k tokens
Sandbox idle        : 15 min → snapshot
Sandbox inactif     : 7 jours → suppression
```

## Pricing model (preview Google)

Public officiel non communiqué stable. Ordres de grandeur observés :
- Antigravity : $0.05–0.30 / interaction (10s–2min)
- Deep Research : $1–3 / run (5–15 min)
- Deep Research Max : $3–7 / run (probable)

Tarification au token, multiplicateur sur les `tool_use_tokens` non clarifié publiquement.

## Sandbox limites (non communiquées)

CPU/RAM/disk non documentés. Empiriquement :
- Capable d'installer matplotlib + deps (~90 MB de paquets pip)
- `tree`, `python3`, `node`, `git`, `curl` préinstallés
- Linux Ubuntu (`bin.usr-is-merged` → Ubuntu 24+), root, isolé via gVisor

## Stratégies d'optimisation tokens

1. **Prompts concis** : input domine le coût. Pas de fluff.
2. **Limiter les sources** inline ou `read_file` agentiques sur gros repos. Préciser dans le prompt quoi lire.
3. **Persister via `/agents`** plutôt que `system_instruction + AGENTS.md` inline répété → caching plus probable côté serveur.
4. **Sandbox reuse** via `environment: "<env_uuid>"` quand multi-tour.
5. **Préférer sync Antigravity** quand DR n'est pas nécessaire (×30 d'écart de coût).
6. **`thinking_summaries: "auto"`** en DR : utile pour debug/UX, coûte un peu (`total_thought_tokens`). Désactiver si pas utile.

## Quota / rate limits

Non documenté publiquement. Comportement observé : pas de throttle sur usage léger. `429 Too Many Requests` possible mais non rencontré pendant nos 8 cas d'usage testés.

## Mesure d'un run

```bash
jq '{
  tokens: .usage,
  latency_via_step_count: (.steps | length),
  agent: .agent
}' response.json
```

Pour comparer plusieurs runs, indexer sur `id`, garder le `_history.jsonl` du `save_response` du `lib.sh`.
