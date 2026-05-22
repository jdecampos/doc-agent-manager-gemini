# 4. Les 3 modes d'exécution

## À retenir
L'API supporte **3 façons d'exécuter** un agent. Tu n'as pas le choix — chaque agent **impose** son mode :

| Mode | Agent concerné | Latence | Comment ça marche |
|---|---|---|---|
| **Synchrone** | Antigravity | 10s à 2min | Tu POST, tu attends, tu reçois |
| **Asynchrone (polling)** | Deep Research | 5–15min | Tu POST → ID, puis GET en boucle jusqu'à `completed` |
| **Streaming (SSE)** | Deep Research | 5–15min | Tu POST → connexion ouverte, le serveur pousse les events en live |

Le flag qui détermine le mode est **`background: true|false`** dans le body POST.

## Mode 1 — Synchrone (Antigravity)

C'est le mode "**je pose une question, j'attends la réponse**", comme un appel HTTP normal.

```bash
# Body sans "background" (ou avec background: false)
curl -X POST .../interactions \
  -d '{
    "agent": "antigravity-preview-05-2026",
    "input": [{"type":"text","text":"..."}],
    "environment": {"type":"remote"}
  }'
# → bloque 10s–2min, puis renvoie la réponse complète avec tous les steps
```

> ⚠️ **Antigravity REFUSE `background: true`** — tu auras un 400 Bad Request.

**Avantages** :
- Simple à coder (un seul appel HTTP)
- Tout est dans la réponse : steps, output, usage

**Inconvénients** :
- Tu **ne vois rien** pendant que l'agent travaille
- Si ta tâche prend > 2 min, des proxies/load balancers risquent de couper la connexion
- Si ton client crashe pendant l'attente, tu perds le résultat (mais l'interaction est persistée serveur-side, tu peux la retrouver via GET)

## Mode 2 — Asynchrone avec polling (Deep Research)

Mode "**je commande, je viendrai voir où ça en est**". Indispensable pour les tâches longues.

```bash
# 1. POST avec background: true — retourne IMMÉDIATEMENT (~1s)
response=$(curl -X POST .../interactions -d '{
  "agent": "deep-research-preview-04-2026",
  "input": [...],
  "background": true,
  "agent_config": {"type": "deep-research", "thinking_summaries": "auto"}
}')
id=$(echo "$response" | jq -r '.id')
# La réponse contient juste : id, status: "in_progress", agent, created, updated

# 2. POLL toutes les 15-30s
while true; do
  status=$(curl .../interactions/$id | jq -r '.status')
  echo "status=$status"
  case "$status" in
    completed) break ;;
    failed|cancelled) echo "❌"; exit 1 ;;
  esac
  sleep 30
done

# 3. Lire le résultat (re-GET final ou utiliser la dernière réponse de poll)
curl .../interactions/$id | jq -r '.steps[-1].content[].text'
```

> 🚫 **Deep Research EXIGE `background: true`** — si tu l'oublies, erreur.

**Avantages** :
- Robuste : ton client peut crasher, redémarrer, le serveur continue
- Économe : 1 GET toutes les 30s suffit
- Facile à reprendre : un autre processus peut récupérer l'interaction via l'`id`

**Inconvénients** :
- Tu vois la progression seulement à granularité du polling (30s en général)
- Le contenu des steps n'apparaît parfois qu'à la fin (pas de feed live)

## Mode 3 — Streaming en SSE (Deep Research, optionnel)

Mode "**je commande et le serveur me parle au fur et à mesure**" via Server-Sent Events.

```bash
curl -N -X POST .../interactions \
  -H "Accept: text/event-stream" \
  -d '{
    "agent": "deep-research-preview-04-2026",
    "input": [...],
    "background": true,
    "stream": true,
    "agent_config": {"type": "deep-research", "thinking_summaries": "auto"}
  }' \
  | while IFS= read -r line; do
      [[ "$line" == data:* ]] || continue
      # parse $line et affiche en temps réel
    done
```

Le `-N` est crucial (no output buffering — sinon tu ne verras rien arriver en live).

Le serveur t'envoie des **events typés** :

```
event: interaction.created
data: {"interaction":{"id":"...","status":"in_progress",...},"event_type":"interaction.created"}

event: interaction.status_update
data: {"interaction_id":"...","status":"in_progress",...}

event: step.start
data: {"index":0,"step":{"type":"thought"},...}

event: step.delta
data: {"index":0,"delta":{"content":{"text":"...","type":"text"},"type":"thought_summary"},...}

event: step.stop
data: {"index":0,...}

event: interaction.completed
data: {"interaction_id":"...","status":"completed",...}
```

**Avantages** :
- Vraie visibilité **live** sur ce que fait l'agent
- Pas besoin de polling

**Inconvénients** :
- Connexion ouverte longue → fragile (load balancer, proxy peuvent couper après ~5 min)
- Plus complexe à parser côté client
- Si la connexion coupe, tu **peux toujours retomber sur le polling** (`GET /interactions/{id}` reste valide)

## Comment choisir ?

| Ton besoin | Mode conseillé |
|---|---|
| Petite tâche Antigravity, simple à coder | **Synchrone** (pas le choix de toute façon) |
| Tâche Deep Research, sans urgence de feedback live | **Polling** |
| Tu veux voir l'agent penser en direct (UX, démo, debug) | **Streaming SSE** |
| Tu veux que ton serveur récupère le résultat même s'il redémarre | **Polling** (plus robuste) |

## Et si la connexion se coupe ?

Bonne nouvelle : **toute interaction est persistée serveur-side**. Même si ton `curl` crashe ou que ton process meurt, tu peux toujours :

```bash
# Récupérer l'état actuel d'une interaction (qu'elle soit en cours ou terminée)
curl .../interactions/$id | jq .
```

Donc **garde toujours l'`interaction_id`** : c'est ta seule façon de reprendre. Les helpers `lib.sh` du projet le sauvegardent automatiquement dans un fichier `.state`.

Direction [`05-cookbook/`](05-cookbook/) pour les recettes.
