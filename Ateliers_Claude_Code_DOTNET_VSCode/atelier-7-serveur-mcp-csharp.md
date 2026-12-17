# Atelier 7 - Connecter une application C# à Claude Code via MCP

## Objectifs

- Comprendre le **Model Context Protocol (MCP)**.
- Exposer des actions métier C# comme outils MCP avec le **SDK MCP officiel pour C#**.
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
| SDK .NET | 8.0 ou plus récent |
| Paquet `ModelContextProtocol.AspNetCore` | Version stable (2.x au moment de la rédaction) : l'option `--prerelease` n'est plus nécessaire |
| Commande `claude` dans le terminal | Nécessaire pour `claude mcp add`. Si vous n'utilisez que l'extension VS Code et que la commande est absente, vous pourrez créer `.mcp.json` à la main (partie 5) |
| Node.js (optionnel) | Pour MCP Inspector, l'outil de test de la partie 3 |

**Remarque sur les versions :** le SDK C# évolue vite. Si un exemple de cet énoncé diffère de la version installée, demandez à Claude de suivre l'API de la version installée plutôt que l'énoncé.

## Partie 1 - Créer le projet

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir McpCsharpLab
cd McpCsharpLab
git init
dotnet new sln -n McpCsharpLab
dotnet new web -n TaskMcpServer
dotnet new xunit -n TaskMcpServer.Tests
dotnet sln add TaskMcpServer TaskMcpServer.Tests
dotnet add TaskMcpServer package ModelContextProtocol.AspNetCore
dotnet add TaskMcpServer.Tests reference TaskMcpServer
dotnet new gitignore
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine de la solution.

**Nouveau :** un projet de tests xUnit est créé dès le départ, ainsi qu'un `.gitignore` qui exclut `bin` et `obj`.

## Partie 2 - Écrire le serveur

Envoyez à Claude :

```text
Dans TaskMcpServer (vérifie l'API de la version installée du SDK ModelContextProtocol) :
- TaskItem : un record (Id int, Title string, Completed bool).
- TaskStore : service métier sans dépendance au SDK MCP, enregistré en singleton. Tâches en mémoire, identifiant entier
  à partir de 1, accès protégé par un verrou (plusieurs appels peuvent arriver en même temps). Méthodes List, Create(title),
  Complete(id), Summary(). Validation : titre vide ou blanc refusé ; tâche introuvable refusée ; tâche déjà terminée refusée,
  chacun avec un message explicite en français (par exemple « Tâche 99 introuvable »).
- TaskTools : classe [McpServerToolType] qui reçoit TaskStore par son constructeur. Méthodes [McpServerTool] avec un nom
  explicite (Name = "list_tasks", "create_task", "complete_task", "task_summary") et [Description] en français sur la
  méthode et sur chaque paramètre : ce que fait l'outil, quand l'utiliser, ce qu'il renvoie. Aucune logique : elles appellent TaskStore.
- Program.cs : AddSingleton<TaskStore>(), AddMcpServer().WithHttpTransport().WithToolsFromAssembly(), puis app.MapMcp("/mcp").
```

Forme attendue (extrait) :

```csharp
[McpServerToolType]
public class TaskTools(TaskStore store)
{
    [McpServerTool(Name = "create_task")]
    [Description("Crée une nouvelle tâche à partir de son titre. À utiliser quand l'utilisateur demande d'ajouter une tâche. Renvoie la tâche créée.")]
    public TaskItem CreateTask([Description("Titre de la tâche, non vide")] string title) => store.Create(title);
}
```

**Pourquoi `Name` explicite ?** Sans lui, le SDK déduit le nom de l'outil à partir du nom de la méthode, et la règle de conversion peut varier selon les versions.

**Pourquoi des noms d'outils imposés ?** Les mêmes noms (`list_tasks`, `create_task`, `complete_task`, `task_summary`, puis `delete_task`) sont utilisés en Java, Python et C#. Les règles d'autorisation (partie 7) et les ateliers 8 et 9 peuvent ainsi y faire référence sans dépendre du langage.

**Pourquoi des descriptions précises ?** Claude choisit l'outil d'après sa description, et remplit les paramètres d'après leur type. Une bonne description dit **ce que fait l'outil, quand l'utiliser et ce qu'il renvoie**.

**Pourquoi valider dans le métier ?** Claude peut envoyer un titre vide ou un identifiant qui n'existe pas. Le serveur doit refuser avec un message clair, que Claude pourra lire et expliquer.

## Partie 3 - Démarrer et vérifier le serveur seul

1. Démarrez le serveur :

```bash
dotnet run --project TaskMcpServer --urls http://127.0.0.1:5000
```

2. Laissez ce terminal ouvert : si le serveur s'arrête, Claude ne peut plus appeler les outils.
3. **Vérifiez l'adresse dans les messages de démarrage.** Elle doit correspondre à `http://127.0.0.1:5000/mcp`. Si le port est déjà occupé, le démarrage échoue : choisissez un autre port et reportez-le partout dans la suite.

4. **Optionnel, mais recommandé : testez le serveur sans Claude** avec MCP Inspector. Dans un second terminal :

```bash
npx @modelcontextprotocol/inspector
```

Dans la page qui s'ouvre, choisissez le transport **Streamable HTTP**, saisissez `http://127.0.0.1:5000/mcp`, connectez-vous, puis listez les outils et appelez `create_task`.

**Pourquoi ?** Si plus tard `/mcp` n'affiche rien, vous saurez si le problème vient du serveur (Inspector échoue aussi) ou de la connexion avec Claude Code (Inspector fonctionne). On isole le maillon défaillant.

## Partie 4 - Tests automatisés

```text
Dans TaskMcpServer.Tests, écris les tests xUnit :
- TaskStoreTests : création, identifiants qui partent de 1, liste, terminer, résumé, titre vide, tâche introuvable,
  tâche déjà terminée. Utilise [Theory] avec [InlineData] pour les titres invalides (vide, espaces).
- TaskToolsTests : instancie TaskTools avec un vrai TaskStore et vérifie que chaque outil délègue correctement.
Exécute dotnet test et corrige les échecs.
```

**À comprendre :** comme les outils sont de simples méthodes C#, on les teste directement, sans démarrer de serveur. Les règles métier sont testées sur `TaskStore`, sans MCP du tout.

Points de contrôle :
- [ ] `dotnet test` réussit.
- [ ] Chaque cas d'erreur (titre vide, tâche introuvable, tâche déjà terminée) a son test.

## Partie 5 - Déclarer le serveur dans Claude Code

1. Ouvrez un **nouveau terminal** à la racine du projet et tapez :

```bash
claude mcp add --transport http --scope project task-mcp-server http://127.0.0.1:5000/mcp
```

Cette commande crée le fichier `.mcp.json` à la racine du projet :

```json
{
  "mcpServers": {
    "task-mcp-server": {
      "type": "http",
      "url": "http://127.0.0.1:5000/mcp"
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
- le serveur est-il démarré, sur le bon port ?
- l'adresse correspond-elle à celle affichée au démarrage ?
- la classe porte-t-elle `[McpServerToolType]` et les méthodes `[McpServerTool]` ?
- `Program.cs` appelle-t-il `WithToolsFromAssembly()` et `MapMcp("/mcp")` ?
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
- Pour les erreurs, Claude doit **rapporter le message de votre serveur** (« tâche 99 introuvable »), pas un message vague. Si Claude ne reçoit qu'un message générique, c'est que le SDK masque le message de certaines exceptions. Demandez à Claude de vérifier comment la version installée du SDK transmet les erreurs d'outil, et d'utiliser le type d'exception prévu pour que votre message parvienne au client.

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
Écris les tests correspondants (suppression valide, tâche inexistante) et exécute dotnet test.
```

Redémarrez le serveur : dans son terminal, `Ctrl+C`, puis relancez `dotnet run --project TaskMcpServer --urls http://127.0.0.1:5000`. Tapez ensuite `/mcp` : **5 outils** doivent apparaître.

**Attention :** les tâches sont stockées **en mémoire**. Chaque redémarrage les efface et les identifiants repartent de 1. Ce n'est pas un bug : c'est la limite d'un stockage en mémoire.

```text
Crée deux tâches, puis supprime la première.
```

Claude doit vous demander une confirmation pour la suppression, conformément à la règle `ask` de la partie 7.

## Partie 9 - Sécuriser le serveur

Un serveur MCP en HTTP sans protection accepte les appels de n'importe quel programme qui peut l'atteindre. On ajoute quatre protections.

**1. N'écouter que sur la machine locale.** Le serveur est lancé avec `--urls http://127.0.0.1:5000` : il est inaccessible depuis une autre machine. N'utilisez jamais `http://0.0.0.0` ou `http://*` sans protection.

**2. Exiger un jeton d'accès, 3. proposer un mode lecture seule, 4. journaliser les appels :**

```text
Sécurise le serveur MCP :
- jeton : un middleware ASP.NET Core, placé avant MapMcp, lit TASK_MCP_TOKEN dans l'environnement et renvoie 401 à toute
  requête qui n'a pas l'en-tête Authorization: Bearer <jeton> correct. Si la variable n'est pas définie, le serveur refuse
  de démarrer avec un message clair ;
- lecture seule : si TASK_MCP_READONLY vaut true, create_task, complete_task et delete_task refusent avec un message
  explicite ; list_tasks et task_summary fonctionnent ;
- journalisation : chaque appel d'outil est journalisé avec ILogger (outil, paramètres, succès ou erreur), sans jamais écrire le jeton ;
- ajoute les tests du mode lecture seule et exécute dotnet test.
```

**Côté Claude Code**, ajoutez l'en-tête dans `.mcp.json` :

```json
{
  "mcpServers": {
    "task-mcp-server": {
      "type": "http",
      "url": "http://127.0.0.1:5000/mcp",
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

Vérifiez dans `git status` qu'aucun fichier de compilation (`bin`, `obj`) ni aucun jeton n'est ajouté.

## Points de contrôle

- [ ] Le serveur fonctionne avec MCP Inspector (si Node.js est disponible).
- [ ] `dotnet test` réussit, cas d'erreur compris.
- [ ] `/mcp` montre `task-mcp-server` connecté avec **5 outils** après la partie 8.
- [ ] Une tâche créée via Claude apparaît dans `list_tasks`.
- [ ] Les erreurs du serveur sont rapportées clairement par Claude.
- [ ] Les outils de lecture ne demandent plus d'autorisation ; `delete_task` demande toujours une confirmation.
- [ ] Sans jeton, la connexion échoue ; en lecture seule, les modifications sont refusées.
- [ ] Vous savez choisir la portée (local, project, user) et le transport (http, stdio).

## Pour aller plus loin

- **Transport stdio** : Claude Code lance lui-même le serveur. Remplacez `WithHttpTransport()` par le transport stdio du SDK dans une application console, puis déclarez le serveur avec `claude mcp add --transport stdio task-mcp-server -- dotnet run --project TaskMcpServer`. Plus de port ni de jeton : seul Claude Code peut parler au serveur.
- **Persistance** : remplacer le stockage en mémoire par un fichier JSON ou une base SQLite, sans toucher aux outils.
- **Ressources et prompts MCP** : en plus des outils, un serveur MCP peut exposer des ressources (données à lire) et des prompts (modèles de demandes).
- **Ateliers 8 et 9** : laissez ce serveur démarré pendant le workflow d'agents, pour créer une tâche de suivi par risque restant.
- **Exposer la bibliothèque de l'Atelier 1** : `search`, `borrow`, `giveBack` comme outils MCP, avec les outils de lecture autorisés et les emprunts soumis à confirmation.
