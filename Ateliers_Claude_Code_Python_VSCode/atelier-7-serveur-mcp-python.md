# Atelier 7 - Connecter une application Python à Claude Code via MCP

## Objectifs

- Comprendre le **Model Context Protocol (MCP)**.
- Exposer des actions métier Python comme outils MCP avec **FastMCP**.
- Connecter ce serveur à Claude Code et l'invoquer en langage naturel.

## Concepts

- **MCP** : protocole standard qui permet à un assistant d'IA d'appeler des outils externes. Votre application Python est le **serveur MCP**, Claude Code le **client**.
- **Outil MCP** : fonction exposée avec un nom, une description (sa docstring) et des paramètres typés. Claude lit la description pour choisir l'outil.
- **Portées** : `local` (vous, ce projet), `project` (fichier `.mcp.json` partagé via Git), `user` (tous vos projets).
- **Transports** : `stdio` (Claude Code lance le serveur lui-même) ou `http` (le serveur tourne séparément). Cet atelier utilise `http`.

## Partie 1 - Créer le projet

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir mcp-python-lab
cd mcp-python-lab
git init
python -m venv .venv
source .venv/bin/activate
pip install fastmcp
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Réactivez l'environnement virtuel dans ce terminal : `source .venv/bin/activate` (Windows : `.venv\Scripts\activate`).

## Partie 2 - Écrire le serveur

```text
Crée server.py avec le framework FastMCP : un serveur « task-mcp-server » qui gère des tâches en mémoire.
Expose via le décorateur @mcp.tool les fonctions list_tasks, create_task(title), complete_task(task_id) et task_summary
(total, terminées, ouvertes). Chaque outil a des annotations de type et une docstring claire en français.
Une tâche introuvable lève une exception explicite.
Termine par : if __name__ == "__main__": mcp.run(transport="http", host="127.0.0.1", port=8000)
```

Forme attendue (extrait) :

```python
from fastmcp import FastMCP

mcp = FastMCP("task-mcp-server")
tasks: list[dict] = []

@mcp.tool
def create_task(title: str) -> dict:
    """Crée une nouvelle tâche avec le titre fourni."""
    task = {"id": len(tasks) + 1, "title": title, "completed": False}
    tasks.append(task)
    return task
```

**Pourquoi une docstring précise ?** Claude choisit l'outil d'après sa description : une description floue conduit à de mauvais choix. Les annotations de type produisent le schéma des paramètres.

## Partie 3 - Démarrer le serveur

1. Dans le terminal ouvert, tapez :

```bash
python server.py
```

2. Laissez ce terminal ouvert : le serveur écoute en HTTP sur `http://127.0.0.1:8000/mcp`.

## Partie 4 - Déclarer le serveur dans Claude Code

1. Ouvrez un **second terminal** : cliquez sur **Terminal > New Terminal** (ou sur l'icône **+** du panneau Terminal).
2. Dans ce nouveau terminal, à la racine du projet, tapez :

```bash
claude mcp add --transport http task-mcp-server http://127.0.0.1:8000/mcp
```

Options :
- `--scope project` écrit la configuration dans `.mcp.json` à la racine, partagée avec l'équipe ;
- `--scope user` rend le serveur disponible dans tous vos projets.

Équivalent en fichier `.mcp.json` :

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

3. Vérification : dans le panneau Claude Code, tapez `/mcp` pour voir l'état du serveur et ses outils, ou lancez `claude mcp list` dans le terminal.

Si aucun outil n'apparaît : le serveur est-il démarré ? L'URL et le port correspondent-ils ? Les fonctions portent-elles `@mcp.tool` ? Le serveur a-t-il été redémarré après modification ?

**Variante stdio** (Claude Code lance le serveur) : dans `server.py`, appelez `mcp.run()` sans argument, puis dans le terminal :

```bash
claude mcp add --transport stdio task-mcp-server -- python server.py
```

## Partie 5 - Invoquer les outils

```text
Utilise le serveur MCP task-mcp-server pour créer une tâche « Préparer la revue de sprint ».
```

```text
Liste toutes les tâches avec les outils MCP.
```

```text
Marque la tâche 1 comme terminée, puis donne-moi le résumé (total, terminées, ouvertes).
```

**À observer :** Claude demande l'autorisation d'utiliser chaque outil MCP, appelle votre application, puis commente le résultat. C'est la différence entre « Claude écrit du code » et « Claude agit sur un service métier réel ».

## Partie 6 - Étendre le serveur

```text
Ajoute un outil delete_task(task_id) avec validation (tâche inexistante), puis explique-moi comment redémarrer le serveur et le tester via MCP.
```

Dans le terminal du serveur, arrêtez avec `Ctrl+C`, relancez `python server.py`, puis tapez `/mcp` dans Claude Code.

## Partie 7 - Gouvernance

- Quels services internes exposer comme outils MCP ?
- Comment limiter les droits (outils en lecture seule, authentification) ?
- Comment tracer les appels (module `logging`, audit) ?
- Quels secrets ne doivent jamais transiter dans un prompt ?

## Points de contrôle

- [ ] `/mcp` montre `task-mcp-server` connecté avec 4 outils.
- [ ] Une tâche créée via Claude apparaît dans `list_tasks`.
- [ ] Vous savez choisir la portée local, project ou user et le transport stdio ou http.
