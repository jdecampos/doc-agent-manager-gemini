# 3. Concepts — Les 3 mots-clés à comprendre

## À retenir
Trois mots-clés se cachent partout dans l'API. Une fois que tu as ces 3-là en tête, tout devient évident :

| Mot | Analogie | Identifiant | Durée de vie |
|---|---|---|---|
| **Agent** | Le **cerveau** | `antigravity-...` ou un id custom (`mon-agent`) | Persistant (Google ou toi) |
| **Environnement** | Le **bureau** (sandbox Linux) | UUID `c6abeaf5-...` | Éphémère (15 min idle → snapshot, 7 jours → suppression) |
| **Interaction** | Une **séance de travail** (cerveau + bureau + tâche) | `v1_Chd...` | Permanente (replay possible) |

## Le schéma à fixer dans ta tête

```
┌────────────────────────────────────────────────────────────┐
│                    INTERACTION (séance)                    │
│                                                            │
│  ┌─────────┐         ┌─────────────────────────┐           │
│  │  AGENT  │  ──→    │     ENVIRONNEMENT       │           │
│  │ cerveau │ pilote  │    (sandbox Linux)      │           │
│  │ Gemini  │         │                         │           │
│  └─────────┘         │  /workspace/  ← fichiers│           │
│                      │  /.agents/    ← persona │           │
│                      │  shell, python, web     │           │
│                      └─────────────────────────┘           │
│                                                            │
│  Input utilisateur ─→  Steps de raisonnement  ─→ Output    │
└────────────────────────────────────────────────────────────┘
```

## Concept #1 — L'agent

**L'agent est un cerveau Gemini configuré pour agir** (pas juste pour répondre du texte).

Il existe **3 agents standards fournis par Google** :
- `antigravity-preview-05-2026` — l'agent général, fait de tout (code, fichiers, web)
- `deep-research-preview-04-2026` — spécialisé recherche web profonde
- `deep-research-max-preview-04-2026` — variante "plus exhaustive mais plus chère"

Tu peux aussi **créer tes propres agents** (chapitre 7 du cookbook) : ils s'appuient sur un des 3 agents standards comme `base_agent`, et ajoutent une **persona persistée** (instructions système, fichiers automatiquement montés, etc.).

## Concept #2 — L'environnement (sandbox)

C'est une **vraie VM Linux Ubuntu** chez Google, isolée par gVisor. L'agent y travaille comme dans son propre ordinateur :
- Il peut exécuter du shell, Python, Node.js
- Il peut écrire et lire des fichiers
- Il peut naviguer sur le web (via un Chrome managé)
- Il peut installer des paquets (`pip install`, `apt install`)

**Ce qu'il faut savoir** :
- `/workspace/` **n'est PAS un mount par défaut**. C'est une convention que les scripts agent utilisent, mais il faut faire `mkdir -p /workspace` avant si tu en as besoin.
- L'agent tourne **en root** (`root root`) dans le sandbox.
- Le sandbox a `tree`, `python3`, `node`, `curl` préinstallés. **Pas** `matplotlib` (il faut `pip install` à la volée si tu veux des graphiques).
- Si tu ne touches plus au sandbox pendant **15 minutes**, Google le **snapshote** (état figé). Tu peux le réveiller plus tard. Après **7 jours d'inactivité**, il est supprimé définitivement.

### Comment "amener" des fichiers dans le sandbox

Via le champ `environment.sources[]` de ta requête. Trois types :

```jsonc
"environment": {
  "type": "remote",
  "sources": [
    // 1. Inline — un fichier dont tu fournis le contenu directement
    {"type": "inline", "target": ".agents/AGENTS.md", "content": "Tu réponds en français..."},

    // 2. Repository — clone Git automatique
    {"type": "repository", "source": "https://github.com/user/repo", "target": "/workspace/repo"},

    // 3. GCS — bucket Google Cloud Storage
    {"type": "gcs", "source": "gs://mon-bucket/data/", "target": "/workspace/data"}
  ]
}
```

> 🚫 **Piège** : `target` **ne peut pas être `/`** (la racine). Toujours un sous-dossier.

## Concept #3 — L'interaction

C'est une **séance de travail complète** : un agent qui exécute une tâche dans un sandbox, du début à la fin.

Une interaction contient :
- Un `id` unique
- Le `prompt` utilisateur de départ
- Une liste de **`steps`** (les étapes de raisonnement de l'agent)
- L'**output final**
- Un compteur d'**usage** (tokens)

### Structure d'un step

Chaque step a un `type` qui décrit ce que l'agent a fait à cette étape :

| Type de step | C'est quoi |
|---|---|
| `thought` | L'agent a réfléchi (et te partage un résumé de sa pensée) |
| `function_call` | L'agent a appelé un outil nommé (`write_file`, `read_file`, `list_files`...) |
| `function_result` | Le résultat de l'outil |
| `code_execution_call` | L'agent a exécuté du shell ou du Python |
| `code_execution_result` | Le stdout/stderr du code |
| `model_output` | L'agent a produit du texte (la réponse à l'utilisateur) |
| `user_input` | (Deep Research uniquement) ton prompt d'origine |

L'output final que tu lis est **toujours dans le dernier step de type `model_output`**.

## Bonus : `AGENTS.md` vs `SKILL.md`

Ce sont des **conventions de fichiers** que les agents lisent automatiquement dans leur sandbox.

### `AGENTS.md` — la persona

Tu places un fichier `.agents/AGENTS.md` dans le sandbox (via `sources`), il contient tes instructions globales :

```markdown
Tu réponds toujours en français.
Termine chaque rapport par une ligne "TL;DR:".
```

➡️ **Auto-chargé au démarrage** du sandbox. Toujours actif dans le contexte de l'agent.

### `SKILL.md` — une capacité spécifique

Tu places `.agents/skills/<nom-de-la-skill>/SKILL.md` avec une convention de frontmatter YAML :

```markdown
---
name: quarterly-report
description: Build a Q1-Q4 sales report
---
# Quarterly Report

Quand on te demande un rapport trimestriel :
1. Construis un tableau markdown des chiffres
2. Calcule la variation trimestre/trimestre
3. Sauvegarde le rapport dans /workspace/report.md
```

➡️ **Lazy-loaded** : l'agent ne lit la skill que **si** il décide qu'elle est pertinente pour la tâche en cours (via un `read_file` actif sur le SKILL.md).

**Pourquoi cette différence ?** Économie de tokens. Si tu as 100 skills, tu ne paies pas pour les 99 qui ne servent pas à la tâche en cours.

## Le multi-tour (conversation continue)

Tu peux enchaîner plusieurs interactions en gardant **2 dimensions** :

1. **L'historique conversationnel** : passe `previous_interaction_id` au prochain appel — l'agent se souvient de tout
2. **L'état du sandbox** : passe l'`environment_id` (en string) — les fichiers créés sont toujours là

Tu peux les combiner ou les dissocier indépendamment :

| Tu veux… | `previous_interaction_id` | `environment` |
|---|---|---|
| Une nouvelle interaction indépendante | (rien) | `{"type":"remote"}` |
| Continuer la conversation, **même sandbox** | l'id précédent | l'env_id (string) |
| Continuer la conversation, **sandbox neuf** | l'id précédent | `{"type":"remote"}` |
| (rare) Nouvelle conversation, **réutiliser un sandbox** | (rien) | l'env_id (string) |

> 🧠 Subtilité de typage : `environment` accepte **soit une string** (= "réutilise cet env_id existant"), **soit un objet** `{"type":"remote", ...}` (= "crée un sandbox neuf").

## Et maintenant ?

Direction [`04-modes-execution.md`](04-modes-execution.md) pour comprendre les 3 façons différentes de lancer un agent (sync, async polling, streaming).
