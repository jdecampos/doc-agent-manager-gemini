# Recette 1 — Hello World (Fibonacci)

## Objectif
Lancer Antigravity sur une tâche simple : écrire un script Python, l'exécuter, lire le résultat.

## Le prompt qu'on envoie
> *"Write a Python script that generates the first 20 Fibonacci numbers and saves them to fibonacci.txt. Then read the file and print its contents."*

## Le script (`hello.sh`)

```bash
#!/usr/bin/env bash
source ../_common/lib.sh    # adapte ce chemin selon où vit lib.sh

body='{
  "agent": "antigravity-preview-05-2026",
  "input": [
    {"type": "text", "text": "Write a Python script that generates the first 20 Fibonacci numbers and saves them to fibonacci.txt. Then read the file and print its contents."}
  ],
  "environment": {"type": "remote"}
}'

echo "→ POST /interactions (peut prendre 30s-2min)"
response=$(gem_post "/interactions" "$body")
save_response "create" "$response"

# Sauve les IDs pour la suite (snapshot)
interaction_id=$(echo "$response" | jq -r '.id')
env_id=$(echo "$response" | jq -r '.environment_id')
state_set INTERACTION_ID "$interaction_id"
state_set ENVIRONMENT_ID "$env_id"

# Affiche le texte final
final_text "$response"
```

## Lancement

```bash
chmod +x hello.sh
./hello.sh
```

## Résultat attendu

```
I have created and executed a Python script to generate the first 20 Fibonacci numbers...

### Contents of `fibonacci.txt`
```text
0
1
1
2
3
...
4181
```
```

## Critères de succès
- ✅ Latence ~10–30 secondes
- ✅ Le texte final mentionne `fibonacci.txt` avec les 20 premiers Fibonacci
- ✅ Les steps contiennent au moins un `code_execution_call` (l'exécution Python) et un `function_call` (le `write_file`)

## Récupérer les fichiers créés (bonus)

L'agent a écrit `generate_fibonacci.py` et `fibonacci.txt` dans le sandbox. Tu peux télécharger le snapshot :

```bash
env_id=$(state_get ENVIRONMENT_ID)
curl -sSL -o snapshot.tar \
  -H "x-goog-api-key: $GEMINI_API_KEY" -H "Api-Revision: 2026-05-20" \
  "https://generativelanguage.googleapis.com/v1beta/files/environment-$env_id:download?alt=media"

mkdir -p extracted && tar -xf snapshot.tar -C extracted
ls extracted/
# → generate_fibonacci.py  fibonacci.txt
```

## Pièges
- **`output_text` est null** dans la réponse — c'est le `final_text` helper qui extrait depuis les `steps`.
- **Latence variable** : Antigravity peut prendre jusqu'à 2 min. Patiente.
- **Le snapshot tar est minimal ici** (~3 KB) parce que l'agent n'a écrit que 2 fichiers. Si l'agent fait un `pip install`, ça peut monter à 90 MB.
