# 1. Introduction — Qu'est-ce que Gemini Managed Agents ?

## À retenir
**Gemini Managed Agents** est une API de Google qui te permet, en **un seul appel HTTP**, de :
1. Provisionner une VM Linux jetable (un "sandbox")
2. Y faire travailler un agent IA (Gemini sous le capot) qui peut **exécuter du code, lire/écrire des fichiers, naviguer sur le web**
3. Récupérer le résultat de son travail

C'est conceptuellement la même chose que **E2B**, **Modal**, ou **Inngest Agent Kit**, mais **entièrement managé par Google** — tu n'as ni VM à provisionner, ni cluster Kubernetes à gérer, ni Docker à configurer.

## Pourquoi c'est différent d'un appel ChatGPT ?

Avec ChatGPT, OpenAI, Claude, etc. (les **Chat Completion APIs**) :
- Tu envoies un prompt texte
- Tu reçois un prompt texte en retour
- L'agent **ne peut rien faire d'autre** que générer du texte. Si tu veux qu'il exécute du Python, il faut que **tu** récupères le code et **tu** l'exécutes toi-même.

Avec Gemini Managed Agents :
- Tu envoies un prompt
- **L'agent se débrouille tout seul** : il écrit un script Python, l'exécute dans son sandbox, lit le résultat, ajuste, recommence
- Tu reçois **le résultat final** + le journal détaillé de ce qu'il a fait
- Tu peux récupérer **les fichiers** qu'il a créés dans le sandbox

C'est l'écart entre "**parler à un assistant**" et "**confier une tâche à un employé virtuel**".

## À quoi ça sert concrètement ?

Quelques cas d'usage testés :
- **Génération de scripts** : *"Calcule les 20 premiers nombres de Fibonacci et sauvegarde-les dans un fichier"* → l'agent écrit le script, l'exécute, te montre le résultat
- **Analyse de repository** : *"Voici un repo Git, fais-moi un résumé du projet"* → l'agent clone le repo, lit les fichiers clés, te répond
- **Génération de rapports** : *"Analyse ces chiffres de vente et fais-moi un rapport avec graphique"* → l'agent calcule, installe matplotlib, génère un PNG, écrit un Markdown
- **Recherche profonde** : *"Compare les solutions X, Y, Z sur internet et fais-moi un rapport sourcé"* → l'agent (mode Deep Research) fait ses recherches, écrit un rapport long avec citations

## Les deux "modèles" disponibles

L'API expose **deux agents** principaux, optimisés pour des usages différents :

| Agent | Identifiant | Pour quoi faire |
|---|---|---|
| **Antigravity** | `antigravity-preview-05-2026` | Tâches courtes/moyennes (10s à 2min) : coder, lire des fichiers, analyser un repo, faire un calcul |
| **Deep Research** | `deep-research-preview-04-2026` | Recherches longues (5–15min) : explorer le web, croiser des sources, produire un rapport sourcé |

Les deux fonctionnent **très différemment** au niveau de l'API (l'un est synchrone, l'autre asynchrone). Le chapitre [`04-modes-execution.md`](04-modes-execution.md) expliquera ça en détail.

## Combien ça coûte ?

À l'heure où ces lignes sont écrites (preview Google) :

| Type de tâche | Coût observé |
|---|---|
| Hello world Antigravity | ~0,05 USD |
| Tâche multi-étapes Antigravity (avec `pip install`) | ~0,05–0,15 USD |
| Rapport Deep Research complet | ~1–3 USD |
| Compute environnement (sandbox) | **gratuit pendant la preview** |

Donc l'écrasante majorité du coût vient des tokens consommés par le modèle.

## Comparaison rapide avec les concurrents

| Solution | Approche | Tu gères quoi ? |
|---|---|---|
| **OpenAI GPT-4 + Code Interpreter** | Code interpreter dans un sandbox managé Python | Rien (mais sandbox limité au Python) |
| **E2B** | SDK pour piloter des sandboxes Firecracker | L'agent + sa boucle (E2B fournit juste l'exécution) |
| **Modal** | Plateforme serverless générale + sandboxes | Beaucoup (code, infra) |
| **Inngest Agent Kit** | Orchestration durable d'agents | L'agent + les steps |
| **Gemini Managed Agents** | API tout-en-un (cerveau + sandbox + boucle) | Rien — un appel HTTP suffit |

Le compromis : **moins de contrôle** sur les détails (tu ne choisis pas la taille du sandbox, ni la version d'Ubuntu, ni les outils pré-installés) — mais **zéro infrastructure** à gérer.

## Et la sécurité ?

- Le sandbox tourne **chez Google**, isolé via **gVisor sur Google Kubernetes Engine**
- Le code exécuté n'a **aucun accès** à tes propres infrastructures
- Les credentials (tokens GitHub, etc.) que tu fournis sont injectés via un **proxy egress sécurisé**, jamais exposés au code dans le sandbox
- Sortie réseau : **illimitée par défaut**, mais tu peux filtrer via une `network.allowlist`

## Et après ?

Direction [`02-quickstart.md`](02-quickstart.md) pour ton premier appel concret.
