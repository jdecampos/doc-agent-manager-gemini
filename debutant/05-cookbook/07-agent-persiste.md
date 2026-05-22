# Recette 7 — Agent persisté (le cycle complet)

## Objectif
Au lieu de recopier ta config (`AGENTS.md`, `system_instruction`, etc.) à chaque appel comme dans la recette 3, on va **figer un agent** côté Google avec un ID custom, et l'invoquer juste par cet ID.

C'est la **vraie valeur production** de l'API.

## Le cycle complet

```
1. POST   /agents              → crée "analyste-fr-test"
2. GET    /agents              → vérifie qu'il apparaît dans la liste
3. GET    /agents/{id}         → relit sa config
4. POST   /interactions        → invoque (agent: "analyste-fr-test")
5. DELETE /agents/{id}         → cleanup
```

## Le script `create.sh`

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

AGENT_ID="${AGENT_ID:-analyste-fr-test}"

agents_md='Tu réponds toujours en français.
Termine chaque rapport par une ligne "TL;DR:".'

body=$(jq -n \
  --arg id "$AGENT_ID" \
  --arg sys "You are a concise financial analyst. Always include a markdown table and a 1-line trend conclusion." \
  --arg agents_md "$agents_md" \
  '{
    id: $id,
    base_agent: "antigravity-preview-05-2026",
    description: "Analyste financier FR avec TL;DR automatique.",
    system_instruction: $sys,
    base_environment: {
      type: "remote",
      sources: [
        {type: "inline", target: ".agents/AGENTS.md", content: $agents_md}
      ]
    }
  }')

response=$(gem_post "/agents" "$body")
save_response "create" "$response"
state_set AGENT_ID "$(echo "$response" | jq -r '.id')"
echo "✅ Agent créé : $AGENT_ID"
```

## Le script `list.sh`

```bash
#!/usr/bin/env bash
source ../_common/lib.sh
gem_get "/agents" | jq '{count: (.agents | length), agents: (.agents | map({id, description}))}'
```

## Le script `invoke.sh` (le vrai test)

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

agent_id=$(state_get AGENT_ID)

# ⚠️ Note : pas de system_instruction, pas de sources, pas de mention "français" ou "TL;DR"
body=$(jq -n --arg agent "$agent_id" '{
  agent: $agent,
  input: [{type:"text", text:"Analyse ces ventes : Q1=80k, Q2=110k, Q3=70k, Q4=95k."}],
  environment: "remote"
}')

response=$(gem_post "/interactions" "$body")
save_response "invoke" "$response"

output=$(final_text "$response")
echo "$output"

# Vérifications
echo ""
echo "Checks (le prompt ne disait NI 'français' NI 'TL;DR') :"
echo "  En français ?       $(echo "$output" | grep -qiE 'trimestre|ventes|tendance' && echo OUI || echo NON)"
echo "  Contient 'TL;DR:' ? $(echo "$output" | grep -q 'TL;DR:' && echo OUI || echo NON)"
```

## Le script `delete.sh` (cleanup)

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

id=$(state_get AGENT_ID)
gem_delete "/agents/$id"
echo "✅ Supprimé : $id"
```

## Lancement

```bash
chmod +x *.sh
./create.sh
./list.sh           # → "analyste-fr-test" apparaît
./invoke.sh         # → rapport en français avec TL;DR (sans qu'on l'ait demandé !)
./delete.sh
./list.sh           # → liste vide
```

## Résultat attendu pour `invoke.sh`

Bien que le prompt ne mentionne **NI** français **NI** TL;DR, la réponse contiendra les deux :

```
En tant qu'analyste financier, voici l'analyse de vos ventes...

### Analyse des Ventes Trimestrielles
| Trimestre | Ventes (k€) | Variation |
| Q1 | 80 | — |
| Q2 | 110 | +37,5% |
...

TL;DR: Les ventes totalisent 355k€...
```

🎯 **Tu as prouvé** que la persona figée fonctionne sans avoir besoin de la rappeler à chaque appel.

## Pourquoi c'est utile pour la production ?

- **Ergonomie** : le body invoke fait ~150 chars (vs 500+ inline). 3× plus court.
- **Sécurité organisationnelle** : seul le créateur de l'agent connaît ses instructions. Les utilisateurs internes peuvent l'invoquer sans connaître la config.
- **Réutilisabilité** : un agent peut être invoqué par N personnes dans ton projet GCP.

## Pièges
- **Pas de versioning** : un `create` avec un ID existant renvoie une erreur. Pour mettre à jour, il faut `delete` + `create`.
- **Max 1000 agents** par projet GCP.
- **`base_agent` ne peut être que `antigravity-preview-05-2026`** — les agents Deep Research ne sont pas customisables pour l'instant.
- **`system_instruction` et `AGENTS.md` sont visibles** par toute personne qui peut lire l'agent. Pas un endroit pour stocker des secrets.
- **`DELETE` retourne un body vide** (convention REST classique, normal).
