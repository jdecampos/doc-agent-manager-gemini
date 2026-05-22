# 2. Quickstart — Ton premier appel en 5 minutes

## À retenir
On va faire 3 choses :
1. **Récupérer une clé API Gemini** et la mettre dans un fichier `.env`
2. **Pinger l'API** pour vérifier que la clé fonctionne
3. **Lancer ton premier agent** avec un prompt simple

À la fin, tu auras vu un agent Gemini :
- Écrire un script Python dans son sandbox
- L'exécuter
- Te renvoyer le résultat

## Pré-requis

### 1. Une clé API Gemini

Va sur [aistudio.google.com](https://aistudio.google.com), connecte-toi avec un compte Google, et crée une clé API. Elle commence par `AIza...`.

> ⚠️ **Garde-la secrète** : qui possède ta clé peut consommer tes crédits.

### 2. Les outils installés

```bash
# macOS (via Homebrew)
brew install jq

# Linux (Debian/Ubuntu)
sudo apt install jq curl
```

`curl` est généralement déjà là sur macOS et Linux.

## Étape 1 — Créer le `.env`

Crée un fichier nommé `.env` à la racine de ton dossier de travail :

```bash
echo 'GEMINI_API_KEY=AIzaTaCleSecreteIci' > .env
```

Ce fichier sera lu par nos scripts. **Ajoute-le à ton `.gitignore`** pour ne jamais le commiter !

```bash
echo '.env' >> .gitignore
```

## Étape 2 — Ping de l'API (smoke test gratuit)

Ce test vérifie juste que ta clé fonctionne. Il appelle l'endpoint `/models` qui est **gratuit** (pas de consommation de crédits) :

```bash
# Charge la clé depuis .env
export $(grep -v '^#' .env | xargs)

# Liste les 5 premiers modèles
curl -sS "https://generativelanguage.googleapis.com/v1beta/models?pageSize=5" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Api-Revision: 2026-05-20" \
  | jq '{count: (.models | length), first_three: (.models[0:3] | map(.name))}'
```

Si tout va bien, tu vois quelque chose comme :

```json
{
  "count": 5,
  "first_three": [
    "models/gemini-2.5-flash",
    "models/gemini-2.5-pro",
    "models/gemini-2.0-flash"
  ]
}
```

✅ **Si tu vois ça**, ta clé marche. Si tu vois une erreur 401, ta clé est mauvaise ou révoquée.

## Étape 3 — Ton premier vrai appel (le "Hello World")

Maintenant on va demander à un agent **Antigravity** de :
> *"Écris un script Python qui calcule les 20 premiers nombres de Fibonacci et les sauvegarde dans `fibonacci.txt`. Puis lis le fichier et affiche son contenu."*

Crée ce script `hello.sh` :

```bash
#!/usr/bin/env bash
# Charge la clé
export $(grep -v '^#' .env | xargs)

# Le body JSON de la requête
read -r -d '' body <<'JSON'
{
  "agent": "antigravity-preview-05-2026",
  "input": [
    {"type": "text", "text": "Write a Python script that generates the first 20 Fibonacci numbers and saves them to fibonacci.txt. Then read the file and print its contents."}
  ],
  "environment": {"type": "remote"}
}
JSON

# L'appel HTTP — peut prendre 30s à 2min, l'agent travaille
echo "→ POST /interactions (l'agent travaille, patiente...)"
response=$(curl -sS -X POST "https://generativelanguage.googleapis.com/v1beta/interactions" \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -H "Api-Revision: 2026-05-20" \
  -d "$body")

# Sauvegarde la réponse
echo "$response" > response.json

# Extrait le texte final (voir explication ci-dessous)
echo "$response" | jq -r '
  (.steps // []) | map(select(.type == "model_output")) | last
  | (.content // []) | map(select(.type? == "text") | .text) | join("\n")
'
```

Rends-le exécutable et lance-le :

```bash
chmod +x hello.sh
./hello.sh
```

Tu devrais voir, après ~20 secondes, quelque chose comme :

```
I have created and executed a Python script to generate the first 20 Fibonacci numbers,
saved them to `fibonacci.txt`, and read the file contents.

### Python Script (`generate_fibonacci.py`)
```python
def generate_fibonacci(n):
    fib = []
    a, b = 0, 1
    for _ in range(n):
        fib.append(a)
        a, b = b, a + b
    return fib
...

### Contents of `fibonacci.txt`
```text
0
1
1
2
3
5
8
...
4181
```
```

🎉 **Bravo, tu as ton premier agent qui code !**

## Décortiqué — Que s'est-il passé exactement ?

### Ce que dit ton body JSON

```json
{
  "agent": "antigravity-preview-05-2026",  ← Quel "cerveau" utiliser
  "input": [{"type": "text", "text": "..."}],  ← Le prompt utilisateur
  "environment": {"type": "remote"}  ← Demande un sandbox neuf
}
```

### Ce que Google fait en coulisses

1. Lit ta requête
2. **Provisionne un sandbox Linux** quelque part dans son cloud
3. Y démarre l'agent Antigravity (un cerveau Gemini avec accès à des outils)
4. L'agent **planifie** : *"je vais écrire un .py, l'exécuter, lire le résultat"*
5. L'agent **agit** : il écrit `generate_fibonacci.py` via un outil `write_file`, le lance via un shell, lit le fichier, écrit son rapport
6. Google te renvoie **tout ce qui s'est passé** dans la réponse

### Pourquoi cet extraction `final_text` tordue ?

> ⚠️ **Le piège #1 d'Antigravity** : la réponse de l'API contient un champ `output_text`, mais en mode synchrone, **il est toujours `null`** !

Le vrai texte final se trouve dans le **dernier step de type `model_output`**. La commande `jq` que tu as utilisée fait exactement ça : prend les steps, filtre ceux de type `model_output`, garde le dernier, en extrait le texte.

Si tu veux voir la liste de tous les steps qu'a faits l'agent :

```bash
jq '.steps | map(.type)' response.json
```

Tu verras typiquement :
```json
["thought", "function_call", "function_result", "code_execution_call", "code_execution_result", "function_call", "function_result", "model_output"]
```

Ça veut dire que l'agent a : (1) réfléchi, (2) appelé l'outil `write_file`, (3) reçu un OK, (4) lancé Python, (5) reçu le stdout, (6) lu le fichier produit, (7) reçu le contenu, (8) rédigé son rapport.

## Ce qui peut mal se passer

| Erreur | Cause probable | Solution |
|---|---|---|
| 401 Unauthorized | Clé API incorrecte | Vérifie `.env` |
| 403 Forbidden | Clé valable mais sans accès Managed Agents | Activer la preview dans AI Studio |
| 400 Bad Request avec `background=true` | Antigravity ne supporte pas l'async | Enlève `background: true` |
| Timeout après 2 min | La tâche prend trop longtemps OU connexion coupée | Ne mets pas de tâche trop lourde sur Antigravity |
| Réponse vide en affichage | Tu as cherché `output_text` au lieu des `steps` | Utilise l'extraction expliquée ci-dessus |

## Et la suite ?

Direction [`03-concepts.md`](03-concepts.md) — on va décortiquer ce que tu viens de faire pour bien poser le vocabulaire (agent, environnement, interaction).
