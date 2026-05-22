# Recette 4 — Cloner un repo Git et l'analyser

## Objectif
Mounter un repository Git public directement dans le sandbox et demander à l'agent de l'analyser.

C'est le cas d'usage type **"developer agent"** — équivalent en simplicité d'un Aider ou Cursor mais sans rien installer localement.

## Le script

```bash
#!/usr/bin/env bash
source ../_common/lib.sh

REPO_URL="${REPO_URL:-https://github.com/octocat/Spoon-Knife}"

body=$(jq -n --arg repo "$REPO_URL" '{
  agent: "antigravity-preview-05-2026",
  input: [{
    type: "text",
    text: "Explore the repo cloned at /workspace/repo. Run `tree -L 2 /workspace/repo` (or `ls -la` if tree is missing), identify the likely entry point, and write a 5-line summary of what the project does. Be factual — do not invent files."
  }],
  environment: {
    type: "remote",
    sources: [
      {type: "repository", source: $repo, target: "/workspace/repo"}
    ]
  }
}')

response=$(gem_post "/interactions" "$body")
save_response "create" "$response"
state_set INTERACTION_ID "$(echo "$response" | jq -r '.id')"
final_text "$response"
```

## Lancement

```bash
chmod +x analyze.sh
./analyze.sh
```

Sur `octocat/Spoon-Knife` (un repo demo officiel GitHub à 3 fichiers), ça prend ~20 s.

## Résultat attendu

L'agent va :
1. Faire `tree -L 2 /workspace/repo || ls -la /workspace/repo`
2. Lire les 3 fichiers (`README.md`, `index.html`, `styles.css`)
3. Re-vérifier avec `ls -la` (discipline anti-hallucination)
4. Produire un résumé en 5 lignes

Ses 5 lignes citeront **exactement** ces 3 fichiers, pas d'invention. C'est notre critère anti-hallucination.

## Pour un repo privé (variante)

Tu peux mounter un repo GitHub privé en ajoutant un credentials dans l'`environment.network.allowlist`. Voir la doc Google officielle pour la syntaxe Basic auth + token GitHub.

## Pour un repo Gitlab / autre

Même schéma : `"source": "https://gitlab.com/..."`. Google fait un `git clone` standard via son proxy egress.

## Pièges
- **Limite à 500 MB** pour `repository`. Un monorepo de 1 GB ne marchera pas — utiliser GCS dans ce cas.
- L'agent reçoit `.git/` (vrai clone, pas tarball). Tu peux lui demander `git log`, `git diff`, etc.
- L'agent peut être **bavard** sur les gros repos (lit beaucoup de fichiers → coût en tokens). Limiter via le prompt (`"only read README and main entry point"`).
- **Le clone se fait via le proxy Google** — pas de leak d'IP perso.
