# Recette 7 — Agent persisté

CRUD complet sur `/agents` + invoke par ID.

## create

```bash
body=$(jq -n --arg id "analyste-fr-test" --arg sys "You are a concise financial analyst..." \
             --arg am 'Tu réponds toujours en français.
Termine chaque rapport par une ligne "TL;DR:".' '{
  id: $id,
  base_agent: "antigravity-preview-05-2026",
  description: "...",
  system_instruction: $sys,
  base_environment: {type:"remote", sources:[{type:"inline", target:".agents/AGENTS.md", content:$am}]}
}')
gem_post "/agents" "$body"
# Latence ~790ms (CRUD pure, pas d'inférence)
```

## list

```bash
gem_get "/agents" | jq '{count: (.agents|length), items: .agents}'
```

**Drift observé** : la liste renvoie `base_agent: null` dans la projection, alors que le détail individuel le contient bien.

## get

```bash
gem_get "/agents/analyste-fr-test"
# Renvoie : id, base_agent, system_instruction, description, base_environment.sources
# Pas de timestamps (created_at/updated_at absents)
```

## invoke

```bash
body=$(jq -n --arg a "analyste-fr-test" '{
  agent: $a,
  input: [{type:"text", text:"Analyse ces ventes : Q1=80k, Q2=110k, Q3=70k, Q4=95k."}],
  environment: "remote"
}')
response=$(gem_post "/interactions" "$body")
final_text "$response"
```

Observations :
- Latence ~22.6s, 2 steps seulement (`thought` + `model_output`)
- **`base_environment` est forké** à chaque invoke → nouveau `environment_id`
- Prompt ne mentionne ni français ni TL;DR → les deux apparaissent quand même (persona persistée OK)
- Body invoke ~150 chars vs ~500 en inline 3a → 3× plus compact

## delete

```bash
gem_delete "/agents/analyste-fr-test"
# Body de réponse vide (200 ou 204 sémantique)
gem_get "/agents" | jq '.agents | length'   # → 0
```

## Mécanique AGENTS.md vs SKILL.md confirmée

Pas de `read_file(.agents/AGENTS.md)` dans les steps d'invoke. Mais le `thought` cite explicitement *"Tu réponds toujours en français"* dans son premier paragraphe → auto-loaded dans le contexte initial. Confirme la distinction (auto vs lazy) observée en cookbook 3.

## Limites

- 1000 agents/projet GCP
- `base_agent` ∈ {`antigravity-preview-05-2026`}, **pas** les Deep Research
- Pas de versioning natif : update = delete + create
- `system_instruction` + `AGENTS.md` lisibles via GET — pas pour secrets
- `create` avec ID existant → 409 Conflict
