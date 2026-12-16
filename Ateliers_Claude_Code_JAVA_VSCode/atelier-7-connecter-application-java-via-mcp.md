# Atelier 7 - Connecter une application Java à Claude Code via MCP

## Objectifs

- Comprendre le **Model Context Protocol (MCP)**.
- Exposer des actions métier d'une application Spring Boot comme outils MCP.
- Connecter ce serveur à Claude Code et l'invoquer en langage naturel.

## Concepts

- **MCP** : protocole standard qui permet à un assistant d'IA d'appeler des outils externes. Votre application Java est le **serveur MCP**, Claude Code le **client**.
- **Outil MCP** : action exposée avec un nom, une description et des paramètres. Claude lit la description pour choisir l'outil.
- **Portées** : `local` (vous, ce projet), `project` (fichier `.mcp.json` partagé via Git), `user` (tous vos projets).

## Partie 1 - Créer le projet

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir mcp-java-lab
cd mcp-java-lab
git init
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Envoyez à Claude :

```text
Crée un projet Spring Boot Maven (groupId com.example, artifactId task-mcp-app, Java 17) avec spring-boot-starter-web
et le starter Spring AI MCP server WebMVC (spring-ai-starter-mcp-server-webmvc). Utilise une propriété spring-ai.version
dans le pom.xml pour pouvoir adapter la version.
```

**Explication :** le starter MCP transforme les méthodes annotées en outils découvrables par un client MCP.

## Partie 2 - Modèle et service

```text
Crée dans com.example.taskmcp : TaskMcpApplication, model/Task (id, title, completed) et service/TaskService.
TaskService stocke les tâches en mémoire et expose des méthodes annotées @Tool :
list_tasks, create_task (title), complete_task (id), task_summary (total, terminées, ouvertes).
Chaque @Tool a un nom et une description claire en français.
Dans TaskMcpApplication, déclare un bean ToolCallbackProvider construit avec MethodToolCallbackProvider
pour enregistrer les outils de TaskService.
```

**Pourquoi des descriptions précises ?** Claude choisit l'outil d'après sa description : une description floue conduit à de mauvais choix.

## Partie 3 - Configuration du serveur

Envoyez à Claude :

```text
Crée src/main/resources/application.yml pour un serveur MCP Spring AI : type SYNC, protocole STREAMABLE, nom task-mcp-server, version 1.0.0, endpoint /mcp.
```

Le fichier doit ressembler à :

```yaml
spring:
  application:
    name: task-mcp-app
  ai:
    mcp:
      server:
        enabled: true
        type: SYNC
        protocol: STREAMABLE
        name: task-mcp-server
        version: 1.0.0
        streamable-http:
          mcp-endpoint: /mcp
```

## Partie 4 - Démarrer le serveur

1. Cliquez sur **Terminal > New Terminal**.
2. Tapez :

```bash
mvn clean package
mvn spring-boot:run
```

3. Laissez ce terminal ouvert : l'endpoint MCP est en général `http://localhost:8080/mcp` (selon la version du starter).

## Partie 5 - Déclarer le serveur dans Claude Code

1. Ouvrez un **second terminal** : cliquez sur **Terminal > New Terminal** (ou sur l'icône **+** du panneau Terminal).
2. Dans ce nouveau terminal, à la racine du projet, tapez :

```bash
claude mcp add --transport http task-mcp-server http://localhost:8080/mcp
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
      "url": "http://localhost:8080/mcp"
    }
  }
}
```

3. Vérification : dans le panneau Claude Code, tapez `/mcp` pour voir l'état du serveur et ses outils, ou lancez `claude mcp list` dans le terminal.

Si aucun outil n'apparaît : l'application est-elle démarrée ? Le starter MCP est-il chargé ? Les méthodes portent-elles `@Tool` ? Le bean `ToolCallbackProvider` existe-t-il ? L'URL correspond-elle à l'endpoint configuré ?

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

**À observer :** Claude demande l'autorisation d'utiliser chaque outil MCP, appelle votre application, puis commente le résultat. C'est la différence entre « Claude écrit du code » et « Claude agit sur un service métier réel ».

## Partie 7 - Étendre le serveur

```text
Ajoute un outil delete_task(id) avec validation (tâche inexistante), puis explique-moi comment redémarrer l'application et le tester via MCP.
```

Dans le terminal du serveur, arrêtez avec `Ctrl+C`, relancez `mvn spring-boot:run`, puis tapez `/mcp` dans Claude Code.

## Partie 8 - Gouvernance

- Quels services internes exposer comme outils MCP ?
- Comment limiter les droits (outils en lecture seule, authentification) ?
- Comment tracer les appels (journalisation, audit) ?
- Quels secrets ne doivent jamais transiter dans un prompt ?

## Points de contrôle

- [ ] `/mcp` montre `task-mcp-server` connecté avec 4 outils.
- [ ] Une tâche créée via Claude apparaît dans `list_tasks`.
- [ ] Vous savez choisir la portée local, project ou user.
