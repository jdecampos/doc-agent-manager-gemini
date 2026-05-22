# 8. Coûts, tokens et limites

## À retenir
- Compute sandbox = **gratuit pendant la preview**
- Tu paies uniquement les **tokens consommés** par le modèle
- Antigravity ~0,05 USD par interaction simple, Deep Research ~1-3 USD par run

## Modèle de facturation

L'API facture en **tokens** comme tous les autres LLMs. Ce qui est compté :

| Catégorie | Sens |
|---|---|
| `total_input_tokens` | Le prompt + les outputs de tools réinjectés dans le contexte |
| `total_output_tokens` | Ce que le modèle a généré comme texte/images |
| `total_thought_tokens` | Les "chain-of-thought" facturés séparément |
| `total_tool_use_tokens` | (Deep Research) Tokens des recherches web internes |
| `total_cached_tokens` | Partie du contexte récupérée du cache (rabais ?) |

## Coûts observés sur nos tests

| Tâche | Tokens total | Coût estimé |
|---|---|---|
| Hello world Fibonacci (Antigravity sync) | ~15k | ~0,05 USD |
| Multi-turn × 3 (Antigravity sync) | ~22k cumulé | ~0,15 USD |
| Agent custom avec matplotlib (Antigravity, 23 steps) | ~40k | ~0,15 USD |
| Repo analysis Spoon-Knife (Antigravity) | ~20k | ~0,07 USD |
| Deep Research polling | ~560k | ~1–2 USD |
| Deep Research streaming | ~700k | ~2–3 USD |
| Invoke d'agent persisté (Antigravity) | ~15k | ~0,05 USD |

## Pourquoi Antigravity coûte beaucoup même pour un "hello world" ?

Le **system prompt d'Antigravity est très gros** (~13 000 tokens input pour un prompt utilisateur de 30 mots). C'est le coût de la "magie" : l'agent inclut sa knowledge sur les tools, la convention `.agents/`, etc.

## Pourquoi Deep Research coûte 30× plus ?

| Raison | Impact |
|---|---|
| Plus de tokens input cumulés (recherches web réintroduites dans le contexte) | ~260k vs ~14k Antigravity |
| Plus de réflexion (`total_thought_tokens`) | ~20k vs 1k |
| Plus d'outputs (rapport long avec citations) | ~22k vs 0,5k |
| Recherches web facturées via `total_tool_use_tokens` | ~250k vs 0 |

## Le bonus du prompt caching

`total_cached_tokens` représente la portion du contexte récupérée du cache (= moins chère). Observations :

| Mode | `total_cached_tokens` |
|---|---|
| Antigravity sync | **0** (cache pas exploité) |
| Deep Research | ~30% du total input |

Donc Deep Research bénéficie d'un mécanisme de cache (probablement entre cycles internes de recherche), Antigravity non.

## Limites strictes

### Limites de taille (sources)

| Type de source | Limite |
|---|---|
| `inline` (par fichier) | 1 MB |
| `inline` (total batch) | 2 MB |
| `repository` (git clone) | 500 MB |
| `gcs` | 2 GB |

### Limites de l'API

- Max **1000 agents managés** par projet GCP
- Compaction de contexte automatique à ~**135 000 tokens** (au-delà, l'historique est résumé/tronqué)

### Limites du sandbox

- Sandbox idle **15 min** → snapshot automatique (mais récupérable)
- Sandbox inactif **7 jours** → suppression définitive
- Pas de quota explicite RAM/CPU/disque communiqué pendant la preview

### Rate limits

Non documentés publiquement pendant la preview. Si tu reçois un **429**, ralentis tes appels.

## Stratégies pour réduire les coûts

1. **Évite les prompts longs** : le coût est dominé par l'input, garde le prompt utilisateur concis.
2. **Limite les `read_file` de gros fichiers** : si tu fais cloner un repo, dis explicitement à l'agent quels fichiers regarder (sinon il va peut-être tout lire).
3. **Préfère Antigravity à Deep Research** quand la tâche peut être résolue sans recherche web profonde. Deep Research est conçu pour des rapports longs, pas pour des questions courtes.
4. **Réutilise les sandboxes** (`environment` en string) pour éviter de re-cloner un repo à chaque turn.
5. **Mets tes prompts longs dans un AGENTS.md** persisté (recette 7) plutôt que dans chaque `system_instruction`. Le caching est plus efficace.

## Debugging quand ça coûte trop

```bash
# Voir le breakdown détaillé d'une interaction
jq '.usage' response.json
```

Si `total_input_tokens` est inattendu, regarde :
- Les `read_file` qui ont chargé des gros fichiers dans le contexte
- Le contenu de `previous_interaction_id` (historique cumulé)
- Si tu as injecté trop de sources `inline`
