# Projet fil rouge - MéridiaTrack

**Formation : Développement augmenté par l'IA**
**Auteur : DR.Ing.Maher HENI**

## 1. Contexte

**MéridiaTrack** est l'application de suivi de livraisons de *Méridia Express*, un transporteur fictif. Le transporteur collecte des colis chez des expéditeurs, les achemine via des plateformes de tri et les remet à des destinataires grâce à des tournées de livreurs.

Aujourd'hui, le suivi repose sur des tableurs et des appels téléphoniques. La direction souhaite une application qui permette de :
- enregistrer les colis et suivre leur statut en temps réel ;
- organiser les tournées des livreurs ;
- informer les destinataires de l'avancement et des retards ;
- fournir aux exploitants des indicateurs de performance.

Dans ce projet, vous ne développez pas seul : vous **construisez et pilotez une équipe d'agents** avec Claude Code, en appliquant tout ce que vous avez vu dans les ateliers (sous-agents, commandes slash, hooks, MCP, workflow d'agents).

## 2. Objectifs pédagogiques

Le projet vous fait mettre en pratique :
- la création de **sous-agents** avec des rôles et des outils bien délimités ;
- l'orchestration d'un **workflow d'agents** avec des points de validation humaine ;
- la création et la connexion d'un ou plusieurs **serveurs MCP** ;
- la **sécurité** du code et des MCP (moindre privilège, validation des entrées, secrets) ;
- les **tests unitaires** et le refactoring sécurisé par les tests ;
- l'automatisation avec des **hooks** et des **commandes slash**.

## 3. Le produit : périmètre fonctionnel

Le cœur applicatif reste volontairement simple, pour que l'effort porte sur les agents et les MCP.

### 3.1 Entités

| Entité | Attributs principaux |
|--------|----------------------|
| Colis (Parcel) | numéro de suivi, expéditeur, destinataire, adresse de livraison, poids, statut, date de promesse |
| Tournée (Route) | identifiant, date, livreur, liste ordonnée de colis |
| Livreur (Driver) | identifiant, nom, zone, capacité en poids |
| Événement de suivi (TrackingEvent) | colis, statut, horodatage, lieu, commentaire |

Toutes les données sont **fictives** : noms, adresses et numéros de téléphone inventés.

### 3.2 Cycle de vie d'un colis

Statuts : `CREATED`, `PICKED_UP`, `IN_TRANSIT`, `OUT_FOR_DELIVERY`, `DELIVERED`, `FAILED_ATTEMPT`, `RETURNED`.

Transitions autorisées :
- `CREATED` vers `PICKED_UP` ;
- `PICKED_UP` vers `IN_TRANSIT` ;
- `IN_TRANSIT` vers `OUT_FOR_DELIVERY` ;
- `OUT_FOR_DELIVERY` vers `DELIVERED` ou `FAILED_ATTEMPT` ;
- `FAILED_ATTEMPT` vers `OUT_FOR_DELIVERY` ou `RETURNED`.

Toute autre transition est refusée avec une erreur explicite.

### 3.3 Règles métier

1. Le numéro de suivi suit le format `MT-AAAAMMJJ-NNNNNN`.
2. Un colis est retourné à l'expéditeur après 3 tentatives de livraison échouées.
3. Un colis est **en retard** si la date de promesse est dépassée et que son statut n'est pas `DELIVERED`.
4. Une tournée ne peut pas dépasser la capacité en poids du livreur.
5. Chaque changement de statut crée un événement de suivi horodaté, non modifiable.
6. Le poids d'un colis est compris entre 0,1 kg et 30 kg.

### 3.4 Fonctionnalités minimales (MVP)

- Créer un colis et obtenir son numéro de suivi.
- Consulter l'historique de suivi d'un colis.
- Faire évoluer le statut d'un colis en respectant les transitions.
- Affecter des colis à une tournée.
- Lister les colis en retard.
- Calculer des indicateurs : taux de livraison au premier passage, nombre de colis en retard, colis par livreur.

Le MVP peut prendre la forme d'une API REST, d'une bibliothèque avec une interface en ligne de commande, ou d'un service au choix. L'interface graphique n'est pas demandée.

## 4. Contraintes

- Langage au choix : **Java**, **Python** ou **.NET (C#)**.
- Stockage simple : mémoire ou base embarquée (H2, SQLite).
- Tout se passe dans **VS Code avec Claude Code**.
- Aucun secret réel dans le dépôt ni dans les prompts ; utilisez des variables d'environnement.
- Aucune donnée personnelle réelle.
- Un point de validation humaine est obligatoire avant toute action sensible : suppression, écriture sur un système externe, publication.

## 5. Ce que vous devez construire

Le produit MéridiaTrack n'est qu'un support. Votre travail principal est de concevoir **un workflow d'agents** qui le fait évoluer, accompagné d'**au moins un serveur MCP**.

Votre équipe d'agents doit comporter :
- au moins **trois sous-agents** avec des rôles distincts et des listes d'outils justifiées ;
- au moins **une commande slash** qui orchestre le workflow ;
- au moins **un hook** de contrôle automatique ;
- au moins **un serveur MCP** que vos agents utilisent ;
- au moins **un point de validation humaine** dans le workflow.

## 6. Trois idées de workflows

Choisissez l'une des trois idées ci-dessous, combinez-en plusieurs, ou proposez la vôtre (voir section 8).

### Idée A - Équipe Scrum simulée

**Principe.** Vous simulez une équipe Scrum complète qui fait évoluer MéridiaTrack sprint après sprint.

| Agent | Rôle | Outils conseillés |
|-------|------|-------------------|
| `product-owner` | Rédige les user stories, les critères d'acceptation et priorise le backlog | Read, Write (dossier `backlog/`) |
| `scrum-master` | Anime la planification, le point quotidien, la revue et la rétrospective ; signale les blocages | Read, Write (dossier `sprint/`) |
| `dev-api` | Développe les endpoints et la logique métier | Read, Edit, Write, Bash |
| `dev-tests` | Écrit les tests unitaires et vérifie les critères d'acceptation | Read, Edit, Write, Bash |
| `dev-qualite` | Relit le code, refactore, documente | Read, Edit, Grep, Glob |

**Déroulé suggéré.**
1. `/sprint-planning` : le product-owner propose un backlog priorisé, le scrum-master découpe en tâches, vous validez le contenu du sprint.
2. `/daily` : chaque développeur rend compte de ce qui est fait, de ce qui est prévu et des blocages.
3. Les développeurs réalisent les tâches et le hook compile ou teste après chaque modification.
4. `/sprint-review` : démonstration des résultats par rapport aux critères d'acceptation.
5. `/retro` : le scrum-master rédige ce qui a bien fonctionné, ce qui doit s'améliorer, et une action concrète pour le sprint suivant.

**MCP possible : `backlog-mcp`.** Il expose les outils `list_stories`, `create_story`, `update_story_status`, `sprint_summary`, à partir d'un fichier JSON ou d'une base SQLite.

**Livrables.** Un backlog de 8 à 12 stories, deux sprints documentés, les comptes rendus de revue et de rétrospective, le code et les tests de la fonctionnalité réalisée.

### Idée B - Chaîne DevOps

**Principe.** Vous construisez la chaîne qui prend le code de MéridiaTrack jusqu'à une livraison prête à déployer.

| Agent | Rôle | Outils conseillés |
|-------|------|-------------------|
| `testeur` | Lance les tests, analyse les échecs, mesure la couverture | Read, Grep, Bash |
| `conteneurisation` | Rédige le Dockerfile et le `docker-compose.yml`, optimise l'image | Read, Write, Bash |
| `pipeline-ci` | Rédige le workflow d'intégration continue (build, tests, analyse) | Read, Write |
| `securite-image` | Relit le Dockerfile et les dépendances : utilisateur non root, versions, secrets | Read, Grep, Glob |
| `release-manager` | Prépare le numéro de version, le journal des changements et la note de livraison | Read, Write |

**Déroulé suggéré.**
1. `/pipeline` lance l'enchaînement : `testeur`, puis `conteneurisation`, puis `securite-image`, puis `pipeline-ci`, puis `release-manager`.
2. Un échec de test arrête la chaîne et ramène vers le développeur.
3. Un point de validation humaine précède la préparation de la release.

**MCP possible : `ci-status-mcp`.** Il expose `get_last_test_report`, `get_coverage`, `list_image_findings`, en lecture seule, à partir des rapports produits par la chaîne.

**Livrables.** Dockerfile et compose fonctionnels, workflow CI, rapport de tests, rapport de sécurité de l'image, note de version.

### Idée C - Qualité et sécurité d'un serveur MCP

**Principe.** MéridiaTrack expose ses fonctionnalités à Claude via un serveur MCP, et vous construisez une équipe d'agents qui teste et audite ce serveur avant de l'ouvrir aux utilisateurs.

**Le serveur `tracking-mcp`.** Il expose par exemple :
- `get_parcel_status(tracking_number)` en lecture ;
- `list_late_parcels()` en lecture ;
- `create_parcel(...)` en écriture ;
- `update_parcel_status(tracking_number, new_status)` en écriture, soumise à validation.

| Agent | Rôle | Outils conseillés |
|-------|------|-------------------|
| `testeur-unitaire` | Écrit et exécute les tests de la logique métier et des outils MCP | Read, Edit, Write, Bash |
| `securite-code` | Revue de code : injections, validation des entrées, secrets, chemins de fichiers | Read, Grep, Glob |
| `audit-mcp` | Audite le serveur MCP : outils exposés, droits, descriptions, journalisation | Read, Grep, Glob |
| `rapporteur` | Consolide les constats, classe par risque, propose les corrections | Read, Write |

**Points que `audit-mcp` examine.**
- **Moindre privilège** : chaque outil fait une seule chose ; les outils de lecture et d'écriture sont séparés.
- **Outils destructifs ou d'écriture** : existent-ils ? sont-ils protégés par une confirmation ?
- **Validation des entrées** : formats, bornes, valeurs autorisées pour chaque paramètre.
- **Descriptions des outils** : claires, sans instruction cachée, sans contenu non maîtrisé inséré dans le texte lu par le modèle.
- **Contenu non fiable** : les commentaires de colis ou les adresses saisis par des tiers ne doivent pas pouvoir contenir d'instructions qui détournent l'agent. Testez avec des textes piégés.
- **Données sensibles** : les noms, adresses et téléphones ne sont renvoyés que si nécessaire.
- **Secrets** : aucun mot de passe ni jeton dans le code, les prompts ou `.mcp.json`.
- **Traçabilité** : chaque appel d'outil est journalisé avec date, outil et paramètres, sans données sensibles.
- **Transport et authentification** : le serveur HTTP n'écoute que sur la machine locale ; une authentification est prévue pour tout usage réel.

**Déroulé suggéré.**
1. `/audit` lance `testeur-unitaire`, puis `securite-code`, puis `audit-mcp`, puis `rapporteur`.
2. Le rapporteur produit `SECURITY_REPORT.md` avec un niveau de risque par constat.
3. Vous corrigez et relancez `/audit` pour constater l'amélioration.

**MCP possible : `security-audit-mcp`.** Il expose `list_exposed_tools`, `check_tool_permissions`, `scan_for_secrets`, qui lisent la configuration et le code du serveur audité.

**Livrables.** Le serveur `tracking-mcp`, ses tests, un rapport d'audit avant correction et un rapport après correction.

## 7. Idées de serveurs MCP supplémentaires

Quelle que soit l'idée choisie, vous pouvez enrichir votre projet avec l'un de ces serveurs :

| Serveur MCP | Outils possibles | Intérêt |
|-------------|------------------|---------|
| `tracking-mcp` | consulter, créer, faire évoluer un colis | Donner aux agents l'accès aux données métier |
| `backlog-mcp` | lister et mettre à jour les stories | Piloter une équipe Scrum |
| `ci-status-mcp` | rapports de tests, couverture, constats d'image | Alimenter une chaîne DevOps |
| `security-audit-mcp` | lister les outils exposés, chercher des secrets | Outiller l'audit |
| `meteo-incident-mcp` | incidents de route fictifs (grève, intempérie) pour recalculer les retards | Enrichir les scénarios de test |
| `notification-mcp` | préparer un message au destinataire (simulé, sans envoi réel) | Travailler la confirmation avant action |

## 8. Libre choix

Vous pouvez créer votre propre projet à condition de respecter les exigences de la section 5 :
- soit une combinaison des idées A, B et C ;
- soit un workflow de votre invention (par exemple : équipe de support client, équipe de revue de code, équipe de documentation) ;
- soit une autre application métier de votre choix à la place de MéridiaTrack, si elle est de taille comparable.

Avant de commencer, rédigez une demi-page qui décrit : votre idée, vos agents et leur rôle, votre serveur MCP et vos outils, votre point de validation humaine.

## 9. Étapes du projet

Chaque participant avance à son propre rythme.

1. **Cadrage** : choisissez votre idée, rédigez la demi-page de cadrage.
2. **Socle** : mettez en place le dépôt, `CLAUDE.md` et le MVP minimal de MéridiaTrack.
3. **Agents** : créez vos sous-agents dans `.claude/agents/`, avec une liste d'outils justifiée.
4. **MCP** : créez et connectez votre serveur MCP, puis vérifiez ses outils avec `/mcp`.
5. **Orchestration** : écrivez la ou les commandes slash et le hook de contrôle.
6. **Exécution** : lancez le workflow, observez, corrigez vos agents.
7. **Sécurité** : appliquez les points de la section 6C à votre serveur MCP et à votre dépôt.
8. **Restitution** : préparez les livrables et présentez votre workflow.

## 10. Livrables

- Le dépôt Git du projet avec un `README.md` (installation, utilisation, schéma du workflow).
- Le dossier `.claude/` : agents, commandes, `settings.json` avec le hook.
- Le fichier `.mcp.json` (ou la commande de déclaration) et le code du serveur MCP.
- Les tests unitaires et leur résultat.
- Un rapport de sécurité (`SECURITY_REPORT.md`).
- Un schéma du workflow : agents, enchaînement, point de validation humaine.
- Une courte présentation : ce qui a bien fonctionné, ce qui a échoué, ce que vous changeriez.

## 11. Critères d'évaluation

| Critère | Ce qui est apprécié |
|---------|---------------------|
| Conception des agents | Rôles clairs, descriptions précises, outils limités au nécessaire |
| Workflow | Enchaînement cohérent, point de validation humaine, gestion des échecs |
| MCP | Outils bien décrits, séparation lecture et écriture, connexion vérifiée |
| Sécurité | Moindre privilège, validation des entrées, absence de secrets, traçabilité |
| Qualité du code | Tests qui passent, code lisible, documentation |
| Reproductibilité | Un tiers peut cloner le dépôt et rejouer le workflow avec le README |
| Esprit critique | Analyse honnête des limites et des erreurs des agents |

## 12. Consignes clés

- Commencez petit : un workflow de trois agents qui fonctionne vaut mieux qu'un workflow de dix agents inachevé.
- Donnez à chaque agent **uniquement** les outils dont il a besoin.
- Relisez chaque diff avant de l'accepter ; Claude propose, vous décidez.
- Faites un commit Git avant chaque étape importante, puis utilisez `/rewind` si besoin.
- Testez vos agents avec des entrées piégées : texte contenant des instructions, valeurs hors bornes, chemins douteux.
- Ne placez jamais de secrets réels dans un prompt, un fichier d'agent ou `.mcp.json`.

## Droits d'auteur

Cet énoncé est la propriété de DR.Ing.Maher HENI. Toute reproduction, diffusion ou modification, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite.
