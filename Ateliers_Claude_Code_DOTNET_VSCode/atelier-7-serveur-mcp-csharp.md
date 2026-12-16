# Atelier 7 - Connecter une application C# à Claude Code via MCP

## Objectifs

- Comprendre le **Model Context Protocol (MCP)**.
- Exposer des actions métier C# comme outils MCP avec le SDK officiel C#.
- Connecter ce serveur à Claude Code et l'invoquer en langage naturel.

## Concepts

- **MCP** : protocole standard qui permet à un assistant d'IA d'appeler des outils externes. Votre application C# est le **serveur MCP**, Claude Code le **client**.
- **Outil MCP** : méthode exposée avec un nom, une description (attribut `Description`) et des paramètres typés. Claude lit la description pour choisir l'outil.
- **Portées** : `local` (vous, ce projet), `project` (fichier `.mcp.json` partagé via Git), `user` (tous vos projets).
- **Transports** : `stdio` (Claude Code lance le serveur lui-même) ou `http` (le serveur tourne séparément). Cet atelier utilise `http`.

## Partie 1 - Créer le projet

1. Dans VS Code, cliquez sur **Terminal > New Terminal** (ou `Ctrl+ù` / `` Ctrl+` ``). Dans le nouveau terminal, tapez :

```bash
mkdir McpCsharpLab
cd McpCsharpLab
git init
dotnet new web -n TaskMcpServer
cd TaskMcpServer
dotnet add package ModelContextProtocol.AspNetCore --prerelease
cd ..
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre. Si besoin, cliquez sur **Terminal > New Terminal**.

## Partie 2 - Écrire le serveur

Envoyez à Claude :

```text
Dans TaskMcpServer, crée :
- Program.cs : AddMcpServer().WithHttpTransport().WithToolsFromAssembly(), puis app.MapMcp("/mcp").
- TaskTools.cs : une classe marquée [McpServerToolType] avec des méthodes [McpServerTool] et [Description] en français :
  ListTasks, CreateTask(string title), CompleteTask(int id), TaskSummary (total, terminées, ouvertes).
  Les tâches sont stockées en mémoire dans un service singleton TaskStore enregistré dans l'injection de dépendances.
  Une tâche introuvable lève une exception explicite.
```

Forme attendue (extrait) :

```csharp
[McpServerToolType]
public class TaskTools(TaskStore store)
{
    [McpServerTool, Description("Crée une nouvelle tâche avec le titre fourni.")]
    public TaskItem CreateTask(string title) => store.Add(title);
}
```

**Pourquoi une description précise ?** Claude choisit l'outil d'après sa description ; une description floue conduit à de mauvais choix. Les types des paramètres produisent le schéma d'appel.

## Partie 3 - Démarrer le serveur

1. Cliquez sur **Terminal > New Terminal**.
2. Tapez :

```bash
cd TaskMcpServer
dotnet run --urls http://localhost:5000
```

3. Laissez ce terminal ouvert : le serveur écoute sur `http://localhost:5000/mcp`.

## Partie 4 - Déclarer le serveur dans Claude Code

1. Ouvrez un **second terminal** : cliquez sur **Terminal > New Terminal** (ou sur l'icône **+** du panneau Terminal).
2. Dans ce nouveau terminal, à la racine du projet, tapez :

```bash
claude mcp add --transport http task-mcp-server http://localhost:5000/mcp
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
      "url": "http://localhost:5000/mcp"
    }
  }
}
```

3. Vérification : dans le panneau Claude Code, tapez `/mcp` pour voir l'état du serveur et ses outils, ou lancez `claude mcp list` dans le terminal.

Si aucun outil n'apparaît : le serveur est-il démarré ? L'URL et le port correspondent-ils ? Les méthodes portent-elles `[McpServerTool]` et la classe `[McpServerToolType]` ? Le serveur a-t-il été redémarré après modification ?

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
Ajoute un outil DeleteTask(int id) avec validation (tâche inexistante), puis explique-moi comment redémarrer le serveur et le tester via MCP.
```

Dans le terminal du serveur, arrêtez avec `Ctrl+C`, relancez `dotnet run --urls http://localhost:5000`, puis tapez `/mcp` dans Claude Code pour rafraîchir la liste des outils.

## Partie 7 - Gouvernance

- Quels services internes exposer comme outils MCP ?
- Comment limiter les droits (outils en lecture seule, authentification, en-tête d'autorisation) ?
- Comment tracer les appels (`ILogger`, audit) ?
- Quels secrets ne doivent jamais transiter dans un prompt ?

## Points de contrôle

- [ ] `/mcp` montre `task-mcp-server` connecté avec 4 outils.
- [ ] Une tâche créée via Claude apparaît dans `ListTasks`.
- [ ] Vous savez choisir la portée local, project ou user.
