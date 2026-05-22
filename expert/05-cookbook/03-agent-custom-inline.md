# Recette 3 — Agent custom inline

3 leviers empilés : `system_instruction` + `AGENTS.md` (inline) + `SKILL.md` (inline). Conflit linguistique délibéré (EN vs FR) pour tester la priorité.

```bash
agents_md='Tu réponds toujours en français.
Utilise matplotlib si une visualisation est utile.
Termine chaque rapport par une ligne "TL;DR:".'

skill_md='---
name: quarterly-report
description: Build a Q1-Q4 sales report
---
# Quarterly Report
1. Tableau markdown des chiffres
2. Variation Q/Q
3. Sauvegarde dans /workspace/report.md'

body=$(jq -n --arg sys "You are a concise financial analyst..." \
             --arg am "$agents_md" --arg sm "$skill_md" '{
  agent:"antigravity-preview-05-2026",
  system_instruction: $sys,
  input:[{type:"text", text:"Analyze: Q1=120k, Q2=140k, Q3=95k, Q4=170k."}],
  environment:{
    type:"remote",
    sources:[
      {type:"inline", target:".agents/AGENTS.md", content:$am},
      {type:"inline", target:".agents/skills/quarterly-report/SKILL.md", content:$sm}
    ]
  }
}')
response=$(gem_post "/interactions" "$body")
```

## Observations clés

- **Latence ~68s, 23 steps**. Pattern : `thought ×5 + function_call ×5 + code_execution_call ×4 + 1 model_output`.
- **AGENTS.md écrase `system_instruction`** sur le conflit langue (FR gagne malgré EN).
- **`SKILL.md` lazy-loaded** : step 1 = `read_file(/.agents/skills/quarterly-report/SKILL.md)`. **`AGENTS.md` auto-loaded** (aucun read_file visible, mais directives présentes dans le contexte du thought initial).
- L'agent **gère lui-même les deps** : `pip install --break-system-packages matplotlib` après ImportError. Convention PEP 668 connue.
- **`/workspace` non monté par défaut** : `mkdir -p /workspace` explicite par l'agent.
- **2 outputs distincts** : `model_output` API ≠ `/workspace/report.md` (l'agent produit des variantes texte/file différentes du même contenu).

## Validation

```bash
# Snapshot — ignore les erreurs tar (pip install rend incohérent)
env_id=$(state_get ENVIRONMENT_ID)
curl -sSL -o snapshot.tar \
  -H "x-goog-api-key: $GEMINI_API_KEY" -H "Api-Revision: 2026-05-20" \
  "$GEM_BASE_URL/files/environment-$env_id:download?alt=media"

# Extraction sélective recommandée (sinon tar plante sur les hardlinks .pyc)
tar -xf snapshot.tar ./workspace/ 2>/dev/null

# Critères
grep -q '^|' workspace/report.md  # tableau markdown
grep -q 'TL;DR' workspace/report.md
test -f workspace/sales_chart.png   # bonus matplotlib
```

## Pièges

- Snapshot ~90 MB après `pip install` (deps matplotlib dans `/usr/local/lib/python3.12/`)
- Tar peut crasher sur hardlinks `.pyc` temporaires créés par pip puis supprimés — utiliser extraction sélective
- `target:` racine `/` → 400. Toujours sous-répertoire.
