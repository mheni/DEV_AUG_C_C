# Atelier 7 - Connecter une application Python à Claude Code via MCP

## Objectifs

- Comprendre le **Model Context Protocol (MCP)**.
- Exposer des actions métier Python comme outils MCP avec **FastMCP**.
- Tester le serveur **sans Claude**, puis avec des tests automatisés.
- Connecter ce serveur à Claude Code, choisir la bonne portée et régler les autorisations.
- Sécuriser le serveur : écoute locale, jeton d'accès, mode lecture seule, journalisation.

## Concepts

- **MCP** : protocole standard qui permet à un assistant d'IA d'appeler des outils externes. Votre application est le **serveur MCP**, Claude Code le **client**.
- **Outil MCP** : action exposée avec un nom, une description et des paramètres typés. Claude lit la description pour choisir l'outil : **écrire une description d'outil, c'est écrire une consigne pour l'IA**.
- **Transports** : `http` (le serveur tourne de son côté, Claude s'y connecte par une adresse) ou `stdio` (Claude Code lance lui-même le serveur). Cet atelier utilise `http`.
- **Portées** : `local` (vous seul, ce projet, c'est la portée par défaut), `project` (fichier `.mcp.json` versionné, partagé avec l'équipe), `user` (vous, dans tous vos projets).
- **Autorisations** : Claude Code demande votre accord avant d'utiliser un outil MCP. Vous pouvez autoriser d'office les outils sans risque et garder une confirmation pour les autres. Un outil MCP s'appelle `mcp__<serveur>__<outil>` dans les règles d'autorisation.
- **Séparer métier et protocole** : la logique (stocker, valider) vit dans une classe ordinaire, testable seule. Les outils MCP ne font que l'appeler.

## Prérequis

| Élément | Version ou remarque |
|---|---|
| Python | 3.10 ou plus récent |
| FastMCP | Dernière version stable (4.x au moment de la rédaction). L'atelier ne fige pas la version : Claude vérifie l'API de la version installée |
| Commande `claude` dans le terminal | Nécessaire pour `claude mcp add`. Si vous n'utilisez que l'extension VS Code et que la commande est absente, vous pourrez créer `.mcp.json` à la main (partie 5) |
| Node.js (optionnel) | Pour MCP Inspector, l'outil de test de la partie 3 |

**Remarque sur les versions :** FastMCP évolue vite. Si un exemple de cet énoncé diffère de la version installée, demandez à Claude de suivre la documentation de la version installée plutôt que l'énoncé.

## Partie 1 - Créer le projet

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir mcp-python-lab
cd mcp-python-lab
git init
python -m venv .venv
source .venv/bin/activate          # Windows : .venv\Scripts\activate
pip install fastmcp pytest pytest-asyncio
pip freeze > requirements.txt
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Réactivez l'environnement virtuel dans ce terminal : `source .venv/bin/activate` (Windows : `.venv\Scripts\activate`). **À refaire dans chaque nouveau terminal.**

## Partie 2 - Écrire le serveur

Envoyez à Claude :

```text
Crée un serveur MCP avec FastMCP (vérifie l'API de la version installée) :
- task_store.py : une classe TaskStore en Python pur, sans dépendance à FastMCP. Tâches en mémoire, identifiant entier
  auto-incrémenté à partir de 1, méthodes list_all, create(title), complete(task_id), summary().
  Validation : titre vide ou blanc refusé ; tâche introuvable refusée ; tâche déjà terminée refusée.
  Chaque refus lève une ValueError avec un message explicite en français (par exemple « Tâche 99 introuvable »).
- server.py : mcp = FastMCP("task-mcp-server"), une instance de TaskStore, et quatre outils déclarés avec @mcp.tool
  et nommés exactement list_tasks, create_task(title), complete_task(task_id), task_summary. Les outils ne contiennent
  aucune logique : ils appellent TaskStore. Annotations de type et docstring en français : ce que fait l'outil,
  quand l'utiliser, ce qu'il renvoie.
- Termine server.py par : if __name__ == "__main__": mcp.run(transport="http", host="127.0.0.1", port=8000)
- Crée un .gitignore adapté à Python (.venv, __pycache__, .pytest_cache).
```

Forme attendue (extrait) :

```python
from fastmcp import FastMCP
from task_store import TaskStore

mcp = FastMCP("task-mcp-server")
store = TaskStore()

@mcp.tool
def create_task(title: str) -> dict:
    """Crée une nouvelle tâche à partir de son titre. À utiliser quand l'utilisateur
    demande d'ajouter une tâche. Renvoie la tâche créée (id, title, completed)."""
    return store.create(title)
```

**Pourquoi des noms d'outils imposés ?** Les mêmes noms (`list_tasks`, `create_task`, `complete_task`, `task_summary`, puis `delete_task`) sont utilisés en Java, Python et C#. Les règles d'autorisation (partie 7) et les ateliers 8 et 9 peuvent ainsi y faire référence sans dépendre du langage.

**Pourquoi des descriptions précises ?** Claude choisit l'outil d'après sa description, et remplit les paramètres d'après leur type. Une bonne description dit **ce que fait l'outil, quand l'utiliser et ce qu'il renvoie**.

**Pourquoi valider dans le métier ?** Claude peut envoyer un titre vide ou un identifiant qui n'existe pas. Le serveur doit refuser avec un message clair, que Claude pourra lire et expliquer.

## Partie 3 - Démarrer et vérifier le serveur seul

1. Démarrez le serveur :

```bash
python server.py
```

Alternative : `fastmcp run server.py --transport http --port 8000`.

2. Laissez ce terminal ouvert : si le serveur s'arrête, Claude ne peut plus appeler les outils.
3. **Vérifiez l'adresse dans les messages de démarrage.** Elle doit correspondre à `http://127.0.0.1:8000/mcp`. Si le port est déjà occupé, le démarrage échoue : choisissez un autre port et reportez-le partout dans la suite.

4. **Optionnel, mais recommandé : testez le serveur sans Claude** avec MCP Inspector. Dans un second terminal :

```bash
npx @modelcontextprotocol/inspector
```

Dans la page qui s'ouvre, choisissez le transport **Streamable HTTP**, saisissez `http://127.0.0.1:8000/mcp`, connectez-vous, puis listez les outils et appelez `create_task`.

**Pourquoi ?** Si plus tard `/mcp` n'affiche rien, vous saurez si le problème vient du serveur (Inspector échoue aussi) ou de la connexion avec Claude Code (Inspector fonctionne). On isole le maillon défaillant.

## Partie 4 - Tests automatisés

```text
Écris les tests pytest :
- tests/test_task_store.py : TaskStore seul (création, identifiants qui partent de 1, liste, terminer, résumé,
  titre vide, tâche introuvable, tâche déjà terminée). Utilise pytest.raises pour les erreurs.
- tests/test_server.py : les outils via le client en mémoire de FastMCP (Client(mcp), sans réseau) :
  les 4 outils sont listés avec les bons noms, create_task puis list_tasks renvoie la tâche, complete_task sur
  une tâche inexistante produit une erreur d'outil. Chaque test repart d'un TaskStore vide.
Configure pytest-asyncio (asyncio_mode = "auto" dans pyproject.toml). Exécute pytest -q et corrige les échecs.
```

**À comprendre :** deux niveaux de tests. Le premier vérifie les **règles métier** sans MCP. Le second vérifie que les **outils sont bien exposés** par le protocole, sans démarrer de serveur ni ouvrir de port.

Points de contrôle :
- [ ] `pytest -q` réussit.
- [ ] Chaque cas d'erreur (titre vide, tâche introuvable, tâche déjà terminée) a son test.

## Partie 5 - Déclarer le serveur dans Claude Code

1. Ouvrez un **nouveau terminal** à la racine du projet et tapez :

```bash
claude mcp add --transport http --scope project task-mcp-server http://127.0.0.1:8000/mcp
```

Cette commande crée le fichier `.mcp.json` à la racine du projet :

```json
{
  "mcpServers": {
    "task-mcp-server": {
      "type": "http",
      "url": "http://127.0.0.1:8000/mcp"
    }
  }
}
```

**Les trois portées, précisément :**
- **sans option** (`local`, par défaut) : la configuration est enregistrée dans vos réglages personnels, pour ce projet seulement. Aucun fichier `.mcp.json` n'est créé ;
- **`--scope project`** : le fichier `.mcp.json` ci-dessus, à committer, pour que toute l'équipe ait le même serveur ;
- **`--scope user`** : le serveur est disponible dans tous vos projets.

**Sans la commande `claude` :** créez `.mcp.json` à la main avec le contenu ci-dessus.

2. Rechargez Claude Code (fermez et rouvrez le panneau). Pour un serveur de portée `project`, Claude Code vous demande de l'**approuver** : acceptez.
3. Tapez `/mcp` dans le panneau Claude Code : `task-mcp-server` doit être connecté avec **4 outils**. Dans le terminal, `claude mcp list` donne la même information.

Si aucun outil n'apparaît, vérifiez dans l'ordre :
- le serveur est-il démarré, et l'environnement virtuel activé dans son terminal ?
- l'adresse et le port correspondent-ils à ceux affichés au démarrage ?
- les fonctions portent-elles `@mcp.tool` ?
- MCP Inspector voit-il les outils (partie 3) ?
- le serveur a-t-il été redémarré après la dernière modification ?

## Partie 6 - Invoquer les outils

```text
Utilise le serveur MCP task-mcp-server pour créer une tâche « Préparer la revue de sprint ».
```

```text
Liste toutes les tâches avec les outils MCP.
```

```text
Marque la tâche 1 comme terminée, puis donne-moi le résumé (total, terminées, ouvertes).
```

Testez aussi les erreurs :

```text
Termine la tâche 99, puis crée une tâche sans titre.
```

**À observer :**
- Claude demande l'autorisation d'utiliser chaque outil, appelle votre application, puis commente le résultat. C'est la différence entre « Claude écrit du code » et « Claude agit sur un service métier réel ».
- Pour les erreurs, Claude doit **rapporter le message de votre serveur** (« tâche 99 introuvable »), pas un message vague. Si le message est vague, demandez à Claude de vérifier comment la version installée de FastMCP transmet le message des exceptions au client.

## Partie 7 - Régler les autorisations

Lire les tâches est sans risque ; les supprimer ne l'est pas. Créez `.claude/settings.json` :

```json
{
  "permissions": {
    "allow": [
      "mcp__task-mcp-server__list_tasks",
      "mcp__task-mcp-server__task_summary"
    ],
    "ask": [
      "mcp__task-mcp-server__delete_task"
    ]
  }
}
```

**Explication :**
- les outils de **lecture** sont autorisés d'office : Claude ne vous dérange plus pour eux ;
- `delete_task` (ajouté en partie 8) demandera **toujours** votre confirmation ;
- les outils non cités (`create_task`, `complete_task`) suivent le comportement par défaut : Claude demande l'autorisation.

Relancez « Liste toutes les tâches » : plus aucune demande d'autorisation.

**À comprendre :** c'est le principe du **moindre privilège**, appliqué côté client. Les ateliers 8 et 9 l'appliquent aux agents.

## Partie 8 - Étendre le serveur

```text
Ajoute un outil delete_task(task_id) : il délègue à une méthode delete du métier, qui refuse une tâche inexistante avec un message explicite.
Écris les tests correspondants (suppression valide, tâche inexistante) et exécute pytest -q.
```

Redémarrez le serveur : dans son terminal, `Ctrl+C`, puis relancez `python server.py`. Tapez ensuite `/mcp` : **5 outils** doivent apparaître.

**Attention :** les tâches sont stockées **en mémoire**. Chaque redémarrage les efface et les identifiants repartent de 1. Ce n'est pas un bug : c'est la limite d'un stockage en mémoire.

```text
Crée deux tâches, puis supprime la première.
```

Claude doit vous demander une confirmation pour la suppression, conformément à la règle `ask` de la partie 7.

## Partie 9 - Sécuriser le serveur

Un serveur MCP en HTTP sans protection accepte les appels de n'importe quel programme qui peut l'atteindre. On ajoute quatre protections.

**1. N'écouter que sur la machine locale.** Le serveur écoute déjà sur `127.0.0.1` (partie 2) : il est inaccessible depuis une autre machine. N'utilisez jamais `0.0.0.0` sans protection.

**2. Exiger un jeton d'accès, 3. proposer un mode lecture seule, 4. journaliser les appels :**

```text
Sécurise le serveur MCP :
- jeton : le serveur lit TASK_MCP_TOKEN dans l'environnement et refuse toute requête HTTP qui n'a pas l'en-tête
  Authorization: Bearer <jeton> correct. Utilise le mécanisme d'authentification ou de middleware prévu par la version
  installée de FastMCP. Si la variable n'est pas définie, le serveur refuse de démarrer avec un message clair ;
- lecture seule : si TASK_MCP_READONLY vaut true, create_task, complete_task et delete_task refusent avec un message
  explicite ; list_tasks et task_summary fonctionnent ;
- journalisation : chaque appel d'outil est journalisé avec le module logging (outil, paramètres, succès ou erreur),
  sans jamais écrire le jeton ;
- ajoute les tests du mode lecture seule et exécute pytest -q.
```

**Côté Claude Code**, ajoutez l'en-tête dans `.mcp.json` :

```json
{
  "mcpServers": {
    "task-mcp-server": {
      "type": "http",
      "url": "http://127.0.0.1:8000/mcp",
      "headers": {
        "Authorization": "Bearer ${TASK_MCP_TOKEN}"
      }
    }
  }
}
```

**Explication :** `${TASK_MCP_TOKEN}` est remplacé au démarrage par la valeur de la variable d'environnement. Le jeton n'est donc **jamais écrit dans le fichier versionné**.

**Tester :**
1. Choisissez un jeton (par exemple `atelier7-secret`). Définissez la variable dans le terminal du serveur, puis redémarrez le serveur :

```bash
export TASK_MCP_TOKEN=atelier7-secret        # Windows PowerShell : $env:TASK_MCP_TOKEN="atelier7-secret"
```

Pour le mode lecture seule, ajoutez de la même façon `TASK_MCP_READONLY=true`.

2. Définissez la même variable dans un terminal, puis relancez VS Code **depuis ce terminal** avec `code .`, pour que Claude Code la voie.
3. `/mcp` : le serveur est connecté. Sans la variable, ou avec un mauvais jeton, la connexion doit échouer.
4. Redémarrez le serveur avec `TASK_MCP_READONLY=true`, puis demandez à Claude de créer une tâche : il doit rapporter le refus.
5. Vérifiez dans le terminal du serveur que chaque appel est journalisé, **sans le jeton**.

## Partie 10 - Gouvernance

- Quels services internes exposer comme outils MCP ? Lesquels ne jamais exposer ?
- Quels outils doivent être en lecture seule ? Lesquels demandent une confirmation humaine ?
- Comment tracer qui a fait quoi (journalisation, audit, conservation des journaux) ?
- Quels secrets ne doivent jamais transiter dans un prompt ni dans un fichier versionné ?
- Un jeton partagé suffit-il en production, ou faut-il une vraie authentification par utilisateur (OAuth, annuaire d'entreprise) ?

## Partie 11 - Documenter et committer

```text
Ajoute à CLAUDE.md une section décrivant le serveur MCP : rôle, outils et leurs règles, commande de démarrage, commande de tests,
variables d'environnement (TASK_MCP_TOKEN, TASK_MCP_READONLY) sans aucune valeur.
```

Puis, dans le terminal :

```bash
git status
git add -A
git commit -m "Serveur MCP de tâches : outils, tests, autorisations, sécurité"
```

Vérifiez dans `git status` qu'aucun fichier de compilation (`.venv`, `__pycache__`) ni aucun jeton n'est ajouté.

## Points de contrôle

- [ ] Le serveur fonctionne avec MCP Inspector (si Node.js est disponible).
- [ ] `pytest -q` réussit, cas d'erreur compris.
- [ ] `/mcp` montre `task-mcp-server` connecté avec **5 outils** après la partie 8.
- [ ] Une tâche créée via Claude apparaît dans `list_tasks`.
- [ ] Les erreurs du serveur sont rapportées clairement par Claude.
- [ ] Les outils de lecture ne demandent plus d'autorisation ; `delete_task` demande toujours une confirmation.
- [ ] Sans jeton, la connexion échoue ; en lecture seule, les modifications sont refusées.
- [ ] Vous savez choisir la portée (local, project, user) et le transport (http, stdio).

## Pour aller plus loin

- **Transport stdio** : Claude Code lance lui-même le serveur, plus besoin de le démarrer à la main. Dans `server.py`, appelez `mcp.run()` sans argument, puis :

```bash
claude mcp add --transport stdio task-mcp-server -- python server.py
```

  Avec stdio, plus de port ni de jeton : seul Claude Code peut parler au serveur. En contrepartie, le serveur n'est accessible qu'à ce client.
- **Persistance** : remplacer le stockage en mémoire par un fichier JSON ou une base SQLite, sans toucher aux outils.
- **Ressources et prompts MCP** : en plus des outils, un serveur MCP peut exposer des ressources (données à lire) et des prompts (modèles de demandes).
- **Ateliers 8 et 9** : laissez ce serveur démarré pendant le workflow d'agents, pour créer une tâche de suivi par risque restant.
- **Exposer la bibliothèque de l'Atelier 1** : `search`, `borrow`, `giveBack` comme outils MCP, avec les outils de lecture autorisés et les emprunts soumis à confirmation.
