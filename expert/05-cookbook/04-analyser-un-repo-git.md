# Recette 4 — Repo analysis

Source `repository` = vrai `git clone` côté serveur via proxy egress.

```bash
body=$(jq -n --arg repo "https://github.com/octocat/Spoon-Knife" '{
  agent:"antigravity-preview-05-2026",
  input:[{type:"text",text:"Explore /workspace/repo. tree -L 2 (fallback ls -la). Identify entry point. 5-line factual summary. NO invented files."}],
  environment:{
    type:"remote",
    sources:[{type:"repository", source:$repo, target:"/workspace/repo"}]
  }
}')
response=$(gem_post "/interactions" "$body")
```

## Observations

- Latence ~20s, 12 steps : `code_exec(tree) → result → read_file ×3 → thought → code_exec(ls) → result → model_output`.
- L'agent **respecte littéralement** la syntaxe shell fallback `||` du prompt (pas de simplification).
- `tree` **est préinstallé** dans le sandbox.
- `git clone` complet : `.git/` accessible (peut faire `git log`, etc.).
- Discipline anti-hallucination : `ls -la` post-read pour valider qu'aucun fichier n'a été manqué (notamment cachés).
- Input tokens : ~18.7k (vs ~14k Antigravity baseline). +5k pour les 3 fichiers lus (très petit repo, ~1.4 KB de contenu).

## Limites sources

| Type | Max |
|---|---|
| `inline` | 1 MB/fichier, 2 MB/batch |
| `repository` | 500 MB |
| `gcs` | 2 GB |

## Repo privé

Ajouter `network.allowlist` avec Basic auth GitHub token. Pattern :

```jsonc
"environment": {
  "type": "remote",
  "sources": [{"type":"repository", "source":"https://github.com/org/repo", "target":"/workspace/repo"}],
  "network": {
    "allowlist": [
      {"domain":"github.com", "transform": {"authorization": "Basic <base64(user:ghp_token)>"}},
      {"domain":"*"}  // catch-all required when allowlist = deny-by-default
    ]
  }
}
```

Credentials injectés côté proxy egress, jamais visibles dans le sandbox.
