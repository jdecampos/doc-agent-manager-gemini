# Documentation — Gemini Managed Agents (API REST)

Cette documentation explique comment utiliser l'API **Gemini Managed Agents** (Antigravity + Deep Research) en cURL pur, sans SDK. Elle est issue d'un cycle complet de tests sur 8 cas d'usage différents.

## Deux versions, deux audiences

Choisis ta version selon ton niveau :

| Version | Pour qui | Approche |
|---|---|---|
| **[`debutant/`](debutant/README.md)** | Devs qui découvrent les agents/LLMs ou la programmation backend | Explications longues, vocabulaire défini, schémas mentaux, ton pédagogique |
| **[`expert/`](expert/README.md)** | Devs à l'aise avec les APIs REST/HTTP et les concepts LLM (tools, context, etc.) | Référence dense, focus sur les subtilités et les pièges, peu de hand-holding |

Le contenu se chevauche — c'est volontaire pour que chaque version se lise indépendamment.

## Ce que tu pourras faire à la fin

- ✅ Lancer un agent qui code dans un sandbox Linux jetable, en 1 appel HTTP
- ✅ Maintenir une conversation multi-tour avec persistance du sandbox
- ✅ Personnaliser un agent avec `AGENTS.md` (persona) et `SKILL.md` (capabilities)
- ✅ Cloner un repo Git dans un sandbox et lui faire analyser le code
- ✅ Utiliser Deep Research pour produire un rapport long avec sources
- ✅ Streamer en live les events d'un agent qui travaille (Server-Sent Events)
- ✅ Sauvegarder un agent custom comme entité réutilisable côté Google

## Pré-requis communs

- Une **clé API Gemini** (`AIza...`) avec l'accès **Managed Agents** activé dans AI Studio
- `curl` (natif macOS/Linux)
- `jq` (`brew install jq` ou `apt install jq`)
- bash 3.2+ (macOS) ou tout shell POSIX

## Coût indicatif

Couvrir l'intégralité des recettes coûte ~**3-5 USD** :
- Antigravity (recettes 1-4 + 7) : ~0,05 USD chacune
- Deep Research (recettes 5-6) : ~1-3 USD chacune

## Structure du repo associé

Le code des exemples vit dans le dossier parent — chaque étape a son dossier dédié :

```
00_setup/          # ping de l'API, valider la clé
01_hello/          # premier appel synchrone
02_multiturn/      # multi-tour + persistance environnement
03a_custom_agent/  # AGENTS.md + SKILL.md inline
03b_repo_analysis/ # clone de repo + analyse
03c_deep_research/ # Deep Research async + polling
03d_stream/        # Deep Research streaming (SSE)
04_save_agent/     # agent persisté côté Google
_common/lib.sh     # helpers bash partagés
```

Les scripts `.sh` sont copiables directement depuis cette doc, ou exécutables depuis ces dossiers.
