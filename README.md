# Développement augmenté par l'IA - Ateliers Claude Code dans VS Code

**Auteur : DR.Ing.Maher HENI**

Ce dépôt rassemble les cahiers d'ateliers de la formation **Développement augmenté par l'IA**. Les participants y apprennent à développer, tester, sécuriser, documenter et refactorer du code avec **Claude Code** dans Visual Studio Code, puis à connecter Claude à des services métier via MCP et à construire un workflow d'agents.

Les ateliers existent en **deux versions équivalentes** : Java ou Python. Choisissez le langage qui correspond à votre contexte, le déroulé pédagogique est le même.

## Structure du dépôt

```text
DEV_AUG_C_C/
├── README.md
├── Ateliers_Claude_Code_JAVA_VSCode/
│   ├── 00-README.md
│   └── atelier-1 ... atelier-8 (.md)
└── Ateliers_Claude_Code_Python_VSCode/
    ├── 00-README.md
    └── atelier-1 ... atelier-8 (.md)
```

| Parcours | Dossier | Outillage |
|----------|---------|-----------|
| Java | [Ateliers_Claude_Code_JAVA_VSCode](Ateliers_Claude_Code_JAVA_VSCode/00-README.md) | JDK 17+, Maven 3.8+, JUnit 5, Mockito, Spring Boot (Atelier 7) |
| Python | [Ateliers_Claude_Code_Python_VSCode](Ateliers_Claude_Code_Python_VSCode/00-README.md) | Python 3.11+, venv, pytest, unittest.mock, FastMCP (Atelier 7) |

## Les 8 ateliers

| N° | Atelier | Java | Python | Fonctionnalités Claude Code abordées |
|----|---------|------|--------|--------------------------------------|
| 1 | Développer des fonctionnalités | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-1-developper-des-fonctionnalites.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-1-developper-des-fonctionnalites.md) | Diff, `CLAUDE.md`, `/init`, références `@` |
| 2 | Sous-agent testeur unitaire | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-2-sous-agent-testeur-unitaire.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-2-sous-agent-testeur-unitaire.md) | Sous-agents, `/agents`, restriction d'outils |
| 3 | Sous-agent revue de sécurité | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-3-sous-agent-revue-de-securite.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-3-sous-agent-revue-de-securite.md) | Agent en lecture seule, rapport de sécurité |
| 4 | Tests unitaires et mocks | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-4-tests-junit5-mockito.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-4-tests-pytest-et-mocks.md) | Mode plan, tests paramétrés, mocks |
| 5 | Comprendre, documenter, moderniser | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-5-comprendre-documenter-moderniser.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-5-comprendre-documenter-moderniser.md) | Exploration, documentation, `/rewind` |
| 6 | Refactoriser les grandes fonctions | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-6-refactoriser-grandes-fonctions.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-6-refactoriser-grandes-fonctions.md) | Plan puis exécution, tests de caractérisation |
| 7 | Connecter une application via MCP | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-7-connecter-application-java-via-mcp.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-7-serveur-mcp-python.md) | Serveur MCP, `claude mcp add`, `/mcp`, `.mcp.json` |
| 8 | Workflow d'agents | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-8-workflow-d-agents.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-8-workflow-d-agents.md) | Orchestration, commande slash, hooks |

## Prérequis communs

- **PC** Windows, macOS ou Linux avec accès Internet et droits d'installation.
- **Visual Studio Code** avec l'extension **Claude Code**.
- **Accès à Claude** : abonnement compatible ou clé API.
- **Git**, configuré avec votre nom et votre e-mail.
- Parcours Java : JDK 17+, Maven 3.8+, Extension Pack for Java.
- Parcours Python : Python 3.11+, extension Python de Microsoft.

## Prérequis de connaissances

- Programmation dans le langage choisi (Java ou Python), notions de tests unitaires, Git et ligne de commande.
- Atelier 7 : notions de REST, et de Spring Boot pour la version Java.
- Atelier 3 : notions de sécurité applicative (bases de l'OWASP Top 10).

## Comment utiliser le dépôt

1. Clonez le dépôt :

```bash
git clone https://github.com/mheni/DEV_AUG_C_C.git
cd DEV_AUG_C_C
```

2. Ouvrez le dossier du parcours choisi et lisez son `00-README.md` (mise en route de Claude Code et conventions).
3. Suivez les ateliers dans l'ordre : chacun s'appuie sur les notions du précédent. L'Atelier 8 réutilise les sous-agents des Ateliers 2 et 3.
4. Pour chaque atelier, créez un projet de travail séparé hors de ce dépôt, afin de ne pas mélanger vos exercices et les supports.

## Principes de travail

- Claude Code **propose**, vous **décidez** : lisez chaque diff avant de l'accepter.
- Faites un commit Git avant chaque étape importante pour pouvoir revenir en arrière.
- Ne saisissez jamais de secrets réels (mots de passe, clés) dans un prompt ou dans un fichier versionné.
- Chaque participant avance à son propre rythme : validez les points de contrôle avant de passer à la suite.

## Droits d'auteur

Ce dépôt et l'ensemble de son contenu sont la propriété de **DR.Ing.Maher HENI**. Le respect des droits d'auteur est obligatoire : toute reproduction, diffusion ou modification, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite. Le code généré par l'IA doit être utilisé dans le respect des licences applicables et des politiques de votre organisation.
