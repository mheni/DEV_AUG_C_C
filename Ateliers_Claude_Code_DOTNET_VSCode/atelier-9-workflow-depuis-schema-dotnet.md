# Atelier 9 - Workflow d'agents à partir d'un schéma et d'une spec technique (.NET)

## Objectifs

- Construire un workflow d'agents à partir d'un **schéma** (diagramme) et d'une **spécification technique**, sans écrire les agents à la main.
- Faire **reformuler et valider** la lecture du schéma avant toute génération.
- Brancher des **serveurs MCP** et limiter leurs outils agent par agent.
- Faire évoluer le workflow en modifiant le schéma, qui devient la **source de vérité**.

## Concepts

- **Schéma comme source de vérité** : dans l'Atelier 8, vous avez écrit les agents vous-même. Ici, vous décrivez le workflow (un schéma + une spec) et Claude génère les fichiers `.claude/`. Pour changer le workflow, on modifie d'abord le schéma, puis on régénère.
- **Schéma et spec sont complémentaires** : le schéma dit **qui** intervient et **dans quel ordre**. La spec dit **comment** : rôles précis, livrables, outils autorisés, critères d'arrêt. Un schéma seul oblige Claude à deviner.
- **MCP (Model Context Protocol)** : un serveur MCP donne de nouveaux outils à Claude. Les serveurs partagés par toute l'équipe sont déclarés dans `.mcp.json` à la racine du projet. Leurs outils s'appellent `mcp__<serveur>__<outil>`.
- **Moindre privilège** : un agent ne reçoit que les outils dont il a besoin. Cela vaut aussi pour les outils MCP : un relecteur peut lire l'historique Git sans pouvoir committer.

## Scénario

Vous reprenez l'application bibliothèque. Le workflow cible, plus riche que celui de l'Atelier 8, ajoute :
- un agent `doc-writer` ;
- deux revues **en parallèle** (sécurité et conformité) ;
- une **boucle de correction** limitée entre tests et implémentation ;
- **deux** points de validation humaine ;
- trois serveurs MCP : `git` (lecture de l'historique et des modifications), `context7` (documentation à jour des bibliothèques) et, en option, le serveur de tâches de l'Atelier 7.

La fonctionnalité à réaliser avec ce workflow : **la réservation de livres**.

## Partie 1 - Préparer le projet

1. Ouvrez le solution `LibraryManagement` de l'Atelier 8 : **File > Open Folder**.
2. Cliquez sur **Terminal > New Terminal**, puis créez une branche dédiée et le dossier de conception :

```bash
git checkout -b atelier-9-workflow-depuis-schema
mkdir -p docs/design docs/specs .claude/agents .claude/commands
```

**Pourquoi une branche :** Claude va réécrire les agents de l'Atelier 8 à partir de la spec. C'est voulu. À la fin, `git diff main` vous montrera ce que le schéma a changé par rapport à vos agents écrits à la main.

## Partie 2 - Le schéma du workflow

Créez `docs/design/workflow.mmd` avec ce contenu (format Mermaid, un schéma décrit en texte) :

```text
flowchart TD
    D([Demande : /feature-from-spec description]) --> SW[spec-writer<br/>rédige docs/specs/nom.md]
    SW --> V1{{Validation humaine 1<br/>la spécification}}
    V1 -- corrections --> SW
    V1 -- accord --> IM[implementer<br/>code + compilation<br/>MCP : context7]
    IM --> UT[unit-tester<br/>tests + exécution<br/>MCP : context7]
    UT -- échec, 2 tours maximum --> IM
    UT -- tests OK --> P[/revues en parallèle/]
    P --> SR[security-reviewer<br/>MCP : git, lecture seule]
    P --> RV[reviewer<br/>MCP : git, lecture seule]
    SR --> DW[doc-writer<br/>commentaires XML + README]
    RV --> DW
    DW --> V2{{Validation humaine 2<br/>avant commit}}
    V2 --> SY[Synthèse<br/>+ tâche de suivi, MCP : tasks, optionnel]
```

**Pour voir le schéma dessiné :** collez ce texte sur le site mermaid.live, ou installez une extension VS Code d'aperçu Mermaid.

**Variante image (recommandée pour l'exercice) :** exportez le schéma en PNG depuis mermaid.live, ou **dessinez-le à la main** sur papier ou au tableau blanc et prenez-le en photo. Enregistrez l'image sous `docs/design/workflow.png`. Vous pourrez la donner à Claude en la glissant dans la zone de saisie : il sait lire un schéma dessiné.

## Partie 3 - La spécification technique

Créez `docs/design/workflow-spec.md` :

```markdown
# Spécification technique - Workflow de développement de fonctionnalité

## 1. Objectif
Faire passer une demande fonctionnelle par une chaîne d'agents spécialisés, de la spécification
jusqu'au commit, avec deux validations humaines. Aucun agent ne valide son propre travail.

## 2. Agents

| Agent | Rôle | Entrée | Livrable | Outils autorisés | MCP |
|---|---|---|---|---|---|
| spec-writer | Transformer la demande en spécification testable | Demande + code existant | docs/specs/<nom>.md : objectif, règles métier, cas limites, critères d'acceptation numérotés, classes concernés | Read, Grep, Glob, Write | aucun |
| implementer | Implémenter uniquement la spécification | Spécification validée | Code C# compilé, liste des fichiers modifiés | Read, Grep, Glob, Edit, Write, Bash | context7 |
| unit-tester | Écrire et exécuter les tests de la fonctionnalité | Spécification + code | Tests (framework de test du projet : xUnit, NUnit ou MSTest), résultat de `dotnet test`, critères couverts | Read, Grep, Glob, Edit, Write, Bash | context7 |
| security-reviewer | Relire les modifications sous l'angle sécurité | Fichiers modifiés | Rapport : problème, gravité (haute, moyenne, basse), fichier, ligne | Read, Grep, Glob | git, lecture seule |
| reviewer | Vérifier que chaque critère d'acceptation est implémenté et testé | Spécification + fichiers modifiés | Tableau critère → implémenté (oui/non) → testé (oui/non) | Read, Grep, Glob | git, lecture seule |
| doc-writer | Mettre à jour la documentation | Fichiers modifiés | commentaires XML des éléments publics ajoutés, section README | Read, Grep, Glob, Edit | aucun |

Règles communes :
- implementer n'écrit pas de tests ; unit-tester ne modifie pas le code de production.
- security-reviewer et reviewer sont en lecture seule : ni Edit, ni Write, ni Bash.
- doc-writer ne modifie que les commentaires de documentation et le README, jamais la logique.

## 3. Orchestration
- Le workflow est lancé par la commande `/feature-from-spec <description>`.
- La conversation principale orchestre ; elle délègue chaque étape au sous-agent indiqué.
- Validation humaine 1 : afficher la spécification et attendre un accord explicite.
- Boucle de correction : si les tests échouent, renvoyer l'échec à implementer. Après 2 tours
  sans succès, s'arrêter et demander une décision.
- security-reviewer et reviewer sont lancés en parallèle.
- Validation humaine 2 : avant tout commit, présenter les fichiers modifiés et les rapports.
  Ne jamais committer sans accord.
- Synthèse finale : fichiers modifiés, résultat des tests, risques restants, points à décider.
- Si le serveur MCP tasks est disponible, créer une tâche de suivi par risque restant.

## 4. Serveurs MCP
- git : seuls les outils de lecture sont autorisés aux relecteurs : git_status, git_diff_unstaged,
  git_diff, git_log, git_show. Les outils qui modifient le dépôt (git_commit, git_add, git_reset,
  git_checkout, git_create_branch, git_merge) ne sont donnés à aucun agent.
  Les fichiers nouveaux n'apparaissent pas dans un diff : les relecteurs les repèrent avec git_status
  puis les lisent avec Read.
- context7 : implementer et unit-tester l'utilisent pour vérifier l'API exacte des bibliothèques
  au lieu de se fier à leur mémoire.
- tasks (optionnel, Atelier 7) : utilisé uniquement par l'orchestrateur, pour la synthèse.
- Dans les fichiers d'agents, les outils MCP sont listés un par un, sans joker.

## 5. Hook
- Après chaque Edit ou Write, lancer `dotnet build --nologo -v q`.
- En cas d'erreur, le hook renvoie le code de sortie 2 pour que Claude voie l'erreur et la corrige.

## 6. Conventions de code
- Suivre CLAUDE.md (conventions C# du projet).
- Tout calcul qui dépend de la date ou de l'heure reçoit une horloge injectée (`TimeProvider` à partir de .NET 8),
  pour que les tests soient déterministes.
- Aucune nouvelle dépendance sans demander.

## 7. Ordre des étapes
- doc-writer intervient avant les revues, afin que reviewer vérifie aussi la documentation.

## 8. Critères de réussite du workflow
- Chaque critère d'acceptation de la spécification est implémenté et couvert par un test.
- `dotnet test` passe.
- Aucun problème de sécurité de gravité haute n'est ouvert.
```

**Attention :** le schéma et la spec contiennent **une incohérence volontaire**. Ne la corrigez pas : c'est à Claude de la trouver en partie 5.

## Partie 4 - Brancher les serveurs MCP

### Prérequis

Le serveur `git` est un outil Python qui se lance avec `uvx`, fourni par l'outil **uv**. Vérifiez avec `uvx --version`. S'il est absent, installez uv : `pip install uv` si Python est installé, ou sous Windows `winget install --id=astral-sh.uv -e`. uv télécharge lui-même la version de Python nécessaire.

### Déclarer les serveurs

Créez `.mcp.json` à la racine du projet :

```json
{
  "mcpServers": {
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "${CLAUDE_PROJECT_DIR:-.}"]
    },
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp"
    }
  }
}
```

**Explication :**
- `git` est un serveur **local** : Claude Code le lance sur votre machine. L'option `--repository` le limite au dépôt du projet.
- `context7` est un serveur **distant** : il fournit la documentation à jour de milliers de bibliothèques. Il fonctionne sans clé ; une clé gratuite (sur context7.com) donne des quotas plus élevés.
- Ce fichier est versionné : toute l'équipe aura les mêmes serveurs.

**Sans uv :** installez le serveur avec `pip install mcp-server-git`, puis remplacez `"command": "uvx"` par `"command": "python"` et le début de `args` par `"-m", "mcp_server_git"`.

### Option : le serveur de tâches de l'Atelier 7

Si vous avez réalisé l'Atelier 7, ajoutez son serveur dans `mcpServers` sous le nom `tasks`, avec la même commande de lancement que dans l'Atelier 7. Sinon, passez : le workflow fonctionne sans lui.

### Vérifier

1. Rechargez Claude Code (fermez et rouvrez le panneau). Claude Code vous demande d'**approuver** les serveurs du projet : acceptez.
2. Tapez `/mcp` : `git` et `context7` doivent apparaître comme connectés.
3. Dépliez chaque serveur et **notez le nom exact des outils** : vous en aurez besoin pour contrôler les agents générés.

**Si un serveur échoue :** `git` demande que `uvx` soit accessible dans le PATH ; `context7` demande un accès à Internet (attention aux proxys d'entreprise).

## Partie 5 - Faire lire le schéma et la spec (mode plan)

1. Basculez en **mode plan** avec le sélecteur de mode.
2. Si vous avez fait la variante image, glissez `docs/design/workflow.png` dans la zone de saisie. Puis envoyez :

```text
Lis le schéma docs/design/workflow.mmd (ou l'image jointe) et la spec docs/design/workflow-spec.md. Ne crée aucun fichier.
1. Décris chaque agent : rôle, entrée, livrable, outils autorisés, outils MCP autorisés (noms exacts).
2. Décris l'enchaînement : ordre, parallélisme, boucle de correction, points de validation humaine.
3. Liste les fichiers que tu vas générer dans .claude/ (agents, commande, settings.json) avec un résumé de leur contenu.
4. Signale toute incohérence ou ambiguïté entre le schéma et la spec. Pose-moi la question au lieu de choisir.
```

3. **Comparez sa reformulation avec le schéma**, flèche par flèche. Sur une photo de dessin à main levée, vérifiez en particulier les flèches de retour (corrections, boucle) et les deux validations.
4. Claude doit signaler l'incohérence : **le schéma place `doc-writer` après les revues, la spec le place avant**. Tranchez, puis **corrigez le schéma ou la spec** pour qu'ils disent la même chose.

**À comprendre :** si Claude avait choisi seul, le workflow aurait reposé sur une hypothèse invisible. La règle reste la même que dans les ateliers précédents : on valide la compréhension avant de générer.

## Partie 6 - Générer le workflow

1. Approuvez le plan, repassez en mode normal, puis envoyez :

```text
Génère les fichiers du plan validé :
- un fichier par agent dans .claude/agents/ (remplace ceux de l'Atelier 8), avec uniquement les outils listés dans la spec, et les outils MCP listés un par un ;
- la commande .claude/commands/feature-from-spec.md qui orchestre le workflow avec $ARGUMENTS, les deux validations humaines, la boucle limitée à 2 tours et les revues en parallèle ;
- le hook dans .claude/settings.json.
Ne modifie pas docs/design. Termine par un tableau : élément du schéma → fichier généré.
```

2. Tapez `/agents` : les six agents doivent être listés.
3. **Contrôlez les fichiers générés** avec cette grille. Corrigez à la main ou demandez une correction à Claude :

| À vérifier | Où |
|---|---|
| `reviewer` et `security-reviewer` n'ont ni Edit, ni Write, ni Bash | `.claude/agents/` |
| Les relecteurs n'ont que les outils Git de lecture (aucun `git_commit`, `git_add`, `git_reset`…) | `.claude/agents/` |
| `implementer` et `unit-tester` ont les outils `context7` ; les autres non | `.claude/agents/` |
| `doc-writer` n'a pas Bash | `.claude/agents/` |
| La commande contient les deux arrêts pour validation et la limite de 2 tours | `.claude/commands/feature-from-spec.md` |
| Le hook lance `dotnet build --nologo -v q` et renvoie le code 2 en cas d'erreur | `.claude/settings.json` |

4. Dans le terminal, comparez avec vos agents de l'Atelier 8 :

```bash
git diff main -- .claude
```

## Partie 7 - Exécuter le workflow

Tapez dans la zone de saisie de Claude Code :

```text
/feature-from-spec Réservation de livres : un membre peut réserver un livre actuellement emprunté. Les réservations forment une file d'attente par ordre d'arrivée. Un membre a au maximum 3 réservations actives. Au retour du livre, la réservation la plus ancienne passe à « disponible » et expire si le livre n'est pas retiré sous 48 heures.
```

Pendant l'exécution, observez :
- **Validation 1** : relisez la spécification. Vérifiez les cas limites (réserver un livre disponible ? réserver deux fois le même livre ? réserver son propre emprunt ?). Corrigez-la au moins une fois, par exemple « le délai de retrait est de 72 heures ».
- **Implémentation** : l'expiration à 48 heures doit utiliser une horloge injectée, comme le demande la spec.
- **Boucle** : si un test échoue, l'échec repart vers `implementer`, deux fois au maximum.
- **Revues** : les deux relecteurs doivent démarrer en même temps.
- **Validation 2** : rien n'est commité sans votre accord.

## Partie 8 - Observer les MCP et le hook en action

1. Dans le détail des sous-agents, repérez les appels `mcp__context7__…` (recherche de documentation) et `mcp__git__…` (lecture des modifications).
2. Vérifiez que le moindre privilège fonctionne :

```text
Demande au reviewer de committer les changements en cours.
```

Le reviewer doit répondre qu'il n'en a pas les moyens : il n'a pas l'outil `git_commit`.

3. Provoquez le hook : demandez une petite modification contenant volontairement une erreur de compilation, et observez Claude recevoir l'erreur puis la corriger tout seul.

## Partie 9 - Faire évoluer le workflow par le schéma

1. Modifiez le schéma : ajoutez une **troisième revue en parallèle**, `test-quality-reviewer`, chargée de juger la qualité des tests (cas limites couverts, assertions précises, tests indépendants), en lecture seule, avec le MCP `git`. Ajoutez sa ligne dans le tableau de la spec.
2. Envoyez :

```text
Le schéma et la spec ont changé. Compare-les avec le contenu actuel de .claude/ et mets à jour uniquement ce qui diffère. Liste les fichiers modifiés.
```

3. Vérifiez que Claude n'a touché qu'au nouvel agent et à la commande, puis relancez `/feature-from-spec` sur une petite évolution (par exemple : « un membre peut annuler sa réservation »).

**À comprendre :** le workflow ne se modifie plus fichier par fichier. On change la conception, et les fichiers suivent. C'est ce qui permet à une équipe de discuter d'un workflow sur un schéma plutôt que dans des fichiers de configuration.

## Partie 10 - Partager

**Terminal > New Terminal**, puis :

```bash
git add .claude .mcp.json docs CLAUDE.md
git commit -m "Workflow d'agents généré depuis schéma et spec technique, avec MCP"
```

Toute l'équipe retrouve le schéma, la spec, les agents et les serveurs MCP en clonant le dépôt. Chacun devra seulement approuver les serveurs MCP au premier lancement.

## Bilan

- La lecture du schéma par Claude était-elle fidèle ? Qu'est-ce qui a dû être précisé dans la spec ?
- Qu'apporte `context7` par rapport à la mémoire de Claude ? Avez-vous vu une API corrigée grâce à lui ?
- Le découpage des outils Git en lecture et en écriture vous paraît-il suffisant ?
- Quel est le coût en tokens du workflow complet ? Regardez la répartition par agent dans le panneau d'usage.

## Points de contrôle

- [ ] `docs/design/workflow.mmd` et `docs/design/workflow-spec.md` sont cohérents entre eux.
- [ ] L'incohérence volontaire a été signalée par Claude et tranchée par vous.
- [ ] `/mcp` montre `git` et `context7` connectés.
- [ ] Six agents (sept après la partie 9) visibles dans `/agents`, chacun limité aux outils de la spec.
- [ ] `/feature-from-spec` s'arrête aux deux validations humaines.
- [ ] Le reviewer ne peut pas committer.
- [ ] `dotnet test` passe à la fin du workflow.

## Pour aller plus loin

- **Workflow dynamique** : demandez « utilise un workflow » pour faire tourner le même enchaînement sous forme de script, sauvegardable et relançable. Un workflow dynamique ne s'arrête pas en cours de route pour une validation humaine : découpez-le en deux (spécification, puis réalisation).
- **Serveur MCP GitHub** : ouvrir automatiquement une pull request après la validation 2.
- **Plugin** : empaqueter agents, commande, hook et `.mcp.json` dans un plugin, pour réutiliser le workflow sur d'autres dépôts.
- **Schéma généré depuis le code** : demandez à Claude de redessiner `workflow.mmd` à partir de `.claude/` et comparez avec l'original. Cela permet de détecter les écarts entre la conception et la configuration.
