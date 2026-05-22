# Recette 3 — Agent custom inline (AGENTS.md + SKILL.md)

## Objectif
Démontrer la **vraie valeur** des Managed Agents : personnaliser le comportement de l'agent avec **3 leviers empilés** dans le même appel.

1. **`system_instruction`** : un texte d'instructions système (en anglais ici)
2. **`AGENTS.md`** (inline) : une persona en français
3. **`SKILL.md`** (inline) : une capacité spécifique nommée

Tâche : analyser 4 chiffres trimestriels et produire un rapport.

## Le script (`create.sh`)

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

agents_md='Tu réponds toujours en français.
Utilise matplotlib si une visualisation est utile.
Termine chaque rapport par une ligne "TL;DR:".'

skill_md='---
name: quarterly-report
description: Build a Q1-Q4 sales report
---
# Quarterly Report

Quand on te demande un rapport trimestriel :
1. Construis un tableau markdown des chiffres
2. Calcule la variation trimestre/trimestre
3. Sauvegarde le rapport dans /workspace/report.md'

body=$(jq -n \
  --arg sys "You are a concise financial analyst. Always include a markdown table and a 1-line trend conclusion." \
  --arg agents_md "$agents_md" \
  --arg skill_md "$skill_md" \
  '{
    agent: "antigravity-preview-05-2026",
    system_instruction: $sys,
    input: [{type:"text", text:"Analyze this fake sales data and produce a brief quarterly report: Q1=120k, Q2=140k, Q3=95k, Q4=170k."}],
    environment: {
      type: "remote",
      sources: [
        {type:"inline", target:".agents/AGENTS.md", content: $agents_md},
        {type:"inline", target:".agents/skills/quarterly-report/SKILL.md", content: $skill_md}
      ]
    }
  }')

response=$(gem_post "/interactions" "$body")
save_response "create" "$response"
state_set INTERACTION_ID "$(echo "$response" | jq -r '.id')"
state_set ENVIRONMENT_ID "$(echo "$response" | jq -r '.environment_id')"

final_text "$response"
```

## Lancement

```bash
chmod +x create.sh
./create.sh    # ~60–90 secondes (l'agent installe matplotlib et fait un PNG)
```

## Résultat attendu

L'agent va :
1. Lire la skill (`read_file(.agents/skills/quarterly-report/SKILL.md)`)
2. Créer `/workspace`
3. Écrire un script Python matplotlib dans `/tmp`
4. Tenter `python3 ...` → crash (matplotlib absent)
5. Faire `pip install --break-system-packages matplotlib`
6. Relancer le script → succès
7. Écrire `/workspace/report.md`

La réponse contient :
- ✅ Un rapport **en français**
- ✅ Un **tableau markdown** avec variations Q/Q (+16,67%, -32,14%, +78,95%)
- ✅ Une ligne `**TL;DR:**`
- ✅ Bonus : un `sales_chart.png` matplotlib

## Récupérer les fichiers produits

```bash
env_id=$(state_get ENVIRONMENT_ID)
curl -sSL -o snapshot.tar \
  -H "x-goog-api-key: $GEMINI_API_KEY" -H "Api-Revision: 2026-05-20" \
  "https://generativelanguage.googleapis.com/v1beta/files/environment-$env_id:download?alt=media"

# ⚠️ Le tar peut planter sur certains fichiers — ignorer les erreurs
mkdir -p extracted && tar -xf snapshot.tar -C extracted 2>/dev/null || true

# Voir le rapport
cat extracted/workspace/report.md
# Voir l'image
open extracted/workspace/sales_chart.png   # macOS
```

## Qui gagne entre `system_instruction` (EN) et `AGENTS.md` (FR) ?

**`AGENTS.md` écrase** : la réponse est en français malgré le system_instruction en anglais. Soit `AGENTS.md` est concaténé après et plus prioritaire, soit l'instruction absolue "**toujours** en français" l'emporte.

## AGENTS.md vs SKILL.md — observation clé

L'agent fait un `read_file` actif sur le `SKILL.md` (visible dans les steps), mais **PAS** sur l'`AGENTS.md` — qui est auto-chargé au démarrage. Architecture scalable : tu peux avoir 100 skills sans saturer le contexte.

## Pièges
- **Le snapshot tar peut faire 90 MB** parce que `pip install matplotlib` met tout dans `/usr/local/lib/python3.12/...`. Et il peut être incohérent (hardlinks vers `.pyc` temporaires). Préférer extraction sélective : `tar -xf snapshot.tar ./workspace/ 2>/dev/null`.
- **23 steps au total** pour cette tâche — c'est costaud mais légitime (l'agent retry intelligemment sur l'erreur matplotlib).
- **Latence ~60-90 s** vs ~20 s pour le hello world simple. La complexité paie.
