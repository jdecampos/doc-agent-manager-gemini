# Version débutant

Bienvenue ! Cette version est faite pour toi si tu **n'as jamais touché** à l'API Gemini Managed Agents, et que tu veux comprendre **pas à pas** comment ça fonctionne avant de te lancer.

Aucune expérience préalable avec les API d'agents n'est requise. Tu dois juste être à l'aise avec :
- Le terminal (ouvrir un shell, lancer un script)
- Lire du JSON
- Faire une requête HTTP (même en mode "j'ai déjà vu un `curl` quelque part")

## Ordre de lecture conseillé

Lis dans cet ordre — chaque chapitre s'appuie sur le précédent.

| # | Fichier | Tu y apprendras… |
|---|---|---|
| 1 | [`01-introduction.md`](01-introduction.md) | Ce qu'est un "agent managé", pourquoi c'est différent d'un simple appel ChatGPT, et à quoi ça sert |
| 2 | [`02-quickstart.md`](02-quickstart.md) | Lancer ton tout premier agent en 5 minutes (clé API + un appel `curl`) |
| 3 | [`03-concepts.md`](03-concepts.md) | Les 3 mots-clés à retenir : **agent**, **environnement**, **interaction** |
| 4 | [`04-modes-execution.md`](04-modes-execution.md) | Les 3 façons de lancer un agent : synchrone, asynchrone, streaming |
| 5 | [`05-cookbook/`](05-cookbook/) | 7 recettes prêtes à l'emploi (du Hello World au multi-tour) |
| 6 | [`06-reference-api.md`](06-reference-api.md) | La liste de tous les endpoints HTTP et leurs paramètres |
| 7 | [`07-pieges-et-gotchas.md`](07-pieges-et-gotchas.md) | Les pièges et bizarreries qui vont t'éviter de perdre du temps |
| 8 | [`08-couts-tokens-limites.md`](08-couts-tokens-limites.md) | Combien ça coûte, quelles sont les limites (RAM, durée, etc.) |

## Comment cette doc est organisée

Chaque chapitre suit toujours la même structure :

1. **À retenir** : 2-3 phrases pour le résumé
2. **Pourquoi c'est important** : le contexte
3. **L'exemple complet** : un script shell que tu peux copier-coller
4. **Décortiqué** : on explique chaque ligne du script
5. **Ce qui peut mal se passer** : les pièges courants

## Tu es perdu ? Voici les bases

Si certains mots dans cette doc te paraissent obscurs, voici les définitions courtes :

| Mot | Définition (très simplifiée) |
|---|---|
| **API REST** | Un site web qui ne renvoie pas des pages HTML mais des données JSON. On parle avec via `curl`. |
| **Agent (LLM)** | Un modèle de langage (Gemini, GPT, Claude…) qui peut **agir** : exécuter du code, lire des fichiers, naviguer sur le web. Pas juste répondre du texte. |
| **Sandbox** | Une VM Linux jetable, isolée. L'agent y travaille comme dans son propre ordinateur. |
| **Token** | L'unité de comptage utilisée pour facturer les LLMs. ~4 caractères = 1 token en moyenne. |
| **JSON** | Le format texte utilisé pour décrire des données structurées dans les API. |

Prêt ? Direction [`01-introduction.md`](01-introduction.md).
