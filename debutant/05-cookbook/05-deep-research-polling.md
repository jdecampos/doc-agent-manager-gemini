# Recette 5 — Deep Research async (polling)

## Objectif
Lancer un agent **Deep Research** qui va passer 5–15 minutes à chercher sur le web et produire un rapport long sourcé.

⚠️ **Coût ~1-3 USD par run.** Ne pas spammer.

## Le flow

```
┌──────────┐  POST /interactions    ┌────────┐
│ Client   │ ─ background:true  ──► │ Google │  (lance le job)
│          │ ◄── id, status:in_progress ─ │        │
│          │                        │        │  (l'agent travaille ~5-15 min)
│          │  GET /interactions/$id │        │
│          │ ─── (poll toutes 30s) ─► │        │
│          │ ◄── status:completed ─ │        │
│          │                        │        │
│          │  Lit final_text         │        │
└──────────┘                        └────────┘
```

## Le script `start.sh` (lance la recherche)

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

body='{
  "agent": "deep-research-preview-04-2026",
  "input": [{"type":"text","text":"Compare en français les offres de sandboxes pour agents IA en 2026 : Inngest Agent Kit, E2B, Modal, et Google Antigravity Managed Agents. Inclure un tableau comparatif avec pricing, limites (RAM/CPU/disque), durée de vie des environnements, support multi-turn, et écosystème SDK. Termine par une recommandation par cas d`'`'`'usage."}],
  "background": true,
  "agent_config": {
    "type": "deep-research",
    "thinking_summaries": "auto"
  }
}'

response=$(gem_post "/interactions" "$body")
save_response "start" "$response"
id=$(echo "$response" | jq -r '.id')
state_set INTERACTION_ID "$id"

echo "✅ Lancé. INTERACTION_ID=$id"
echo "👉 ./poll.sh pour suivre"
```

## Le script `poll.sh` (attend la complétion)

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

id=$(state_get INTERACTION_ID)
INTERVAL=30
ELAPSED=0

while true; do
  response=$(gem_get "/interactions/$id")
  status=$(echo "$response" | jq -r '.status')
  printf "[%4ds] status=%s\n" "$ELAPSED" "$status"

  case "$status" in
    completed)
      save_response "poll_completed" "$response"
      final_text "$response" > "$(out_dir)/report.md"
      echo "✅ Rapport dans $(out_dir)/report.md"
      exit 0
      ;;
    failed|cancelled)
      echo "❌ Status terminal : $status"
      exit 1
      ;;
  esac

  sleep "$INTERVAL"
  ELAPSED=$((ELAPSED + INTERVAL))
done
```

## Lancement

```bash
./start.sh    # retourne en ~1 seconde
./poll.sh     # tourne 5–15 minutes
```

## Résultat attendu

Un rapport markdown de 100-300 lignes avec :
- Une intro contextuelle
- Un **tableau comparatif** (les plateformes en lignes ou colonnes)
- Des **sections détaillées** par plateforme
- Des **citations** `[cite: N]` partout
- Une **liste de sources URL** à la fin (jusqu'à 50)
- Une **recommandation par cas d'usage**

Exemple d'une section :
```markdown
### E2B : L'Approche Matérielle par MicroVM (Firecracker)

E2B a été conçu spécifiquement [...] **Firecracker** [cite: 7, 9]. Cette technologie de
virtualisation [...] offre une isolation au niveau matériel [cite: 8].
```

## Différences vs Antigravity

| | Antigravity | Deep Research |
|---|---|---|
| `background` | refuse `true` (400) | exige `true` (sinon 400) |
| Latence | 10s–2min | 5–15min |
| Coût | ~$0.05 | ~$1–3 |
| Tokens consommés | ~15-50k | ~500k–1M |
| Recherches web | tu dois lui demander | intégré, invisible dans les steps |
| Citations sourcées | non | oui, structurées |

## Comportement bizarre observé

Deep Research **ne te montre PAS** ses recherches web dans les `steps[]` (contrairement à Antigravity qui te montre chaque tool call). Tu ne vois que :
- 1 `user_input` (ton prompt)
- 1 ou plusieurs `thought` (raisonnement)
- 1 ou plusieurs `model_output` (le rapport)

Le coût des recherches apparaît dans `usage.total_tool_use_tokens` (peut être 200k+).

## Pièges
- **Ne JAMAIS** lancer Deep Research sans `background: true` — 400.
- Si tu perds la connexion, **garde l'`id`** : le job continue côté Google, tu peux toujours `GET` plus tard.
- Le sandbox d'une Deep Research n'a **pas** d'intérêt — pas de fichiers générés à télécharger. Inutile de faire `download_env`.
- **Variabilité** : même prompt, run 1 et run 2 peuvent produire des rapports de tailles très différentes (32 KB vs 54 KB observés). Deep Research n'est pas déterministe.
