# Développement augmenté par l'IA - Ateliers Claude Code dans VS Code

**Auteur : DR.Ing.Maher HENI**

Ce dépôt rassemble les cahiers d'ateliers de la formation **Développement augmenté par l'IA**. Vous y apprenez à développer, tester, sécuriser, documenter et refactorer du code avec **Claude Code** dans Visual Studio Code, puis à connecter Claude à des services métier via MCP et à construire un workflow d'agents.

Les ateliers existent en **trois versions équivalentes** : Java, Python ou .NET (C#). Choisissez le langage qui correspond à votre contexte : le déroulé est le même.

## Structure du dépôt

```text
DEV_AUG_C_C/
├── README.md
├── Ateliers_Claude_Code_JAVA_VSCode/
├── Ateliers_Claude_Code_Python_VSCode/
└── Ateliers_Claude_Code_DOTNET_VSCode/
```

| Parcours | Dossier | Outillage |
|----------|---------|-----------|
| Java | [Ateliers_Claude_Code_JAVA_VSCode](Ateliers_Claude_Code_JAVA_VSCode/00-README.md) | JDK 17+, Maven 3.8+, JUnit 5, Mockito, Spring Boot (Atelier 7) |
| Python | [Ateliers_Claude_Code_Python_VSCode](Ateliers_Claude_Code_Python_VSCode/00-README.md) | Python 3.11+, venv, pytest, unittest.mock, FastMCP (Atelier 7) |
| .NET | [Ateliers_Claude_Code_DOTNET_VSCode](Ateliers_Claude_Code_DOTNET_VSCode/00-README.md) | .NET SDK 8+, xUnit, NSubstitute, SDK MCP C# (Atelier 7) |

## Les 8 ateliers

| N° | Atelier | Java | Python | .NET |
|----|---------|------|--------|------|
| 1 | Développer des fonctionnalités | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-1-developper-des-fonctionnalites.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-1-developper-des-fonctionnalites.md) | [.NET](Ateliers_Claude_Code_DOTNET_VSCode/atelier-1-developper-des-fonctionnalites.md) |
| 2 | Sous-agent testeur unitaire | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-2-sous-agent-testeur-unitaire.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-2-sous-agent-testeur-unitaire.md) | [.NET](Ateliers_Claude_Code_DOTNET_VSCode/atelier-2-sous-agent-testeur-unitaire.md) |
| 3 | Sous-agent revue de sécurité | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-3-sous-agent-revue-de-securite.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-3-sous-agent-revue-de-securite.md) | [.NET](Ateliers_Claude_Code_DOTNET_VSCode/atelier-3-sous-agent-revue-de-securite.md) |
| 4 | Tests unitaires et mocks | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-4-tests-junit5-mockito.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-4-tests-pytest-et-mocks.md) | [.NET](Ateliers_Claude_Code_DOTNET_VSCode/atelier-4-tests-xunit-et-mocks.md) |
| 5 | Comprendre, documenter, moderniser | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-5-comprendre-documenter-moderniser.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-5-comprendre-documenter-moderniser.md) | [.NET](Ateliers_Claude_Code_DOTNET_VSCode/atelier-5-comprendre-documenter-moderniser.md) |
| 6 | Refactoriser les grandes fonctions | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-6-refactoriser-grandes-fonctions.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-6-refactoriser-grandes-fonctions.md) | [.NET](Ateliers_Claude_Code_DOTNET_VSCode/atelier-6-refactoriser-grandes-methodes.md) |
| 7 | Connecter une application via MCP | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-7-connecter-application-java-via-mcp.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-7-serveur-mcp-python.md) | [.NET](Ateliers_Claude_Code_DOTNET_VSCode/atelier-7-serveur-mcp-csharp.md) |
| 8 | Workflow d'agents | [Java](Ateliers_Claude_Code_JAVA_VSCode/atelier-8-workflow-d-agents.md) | [Python](Ateliers_Claude_Code_Python_VSCode/atelier-8-workflow-d-agents.md) | [.NET](Ateliers_Claude_Code_DOTNET_VSCode/atelier-8-workflow-d-agents.md) |

## Prérequis communs

- PC Windows, macOS ou Linux avec accès Internet et droits d'installation.
- Visual Studio Code avec l'extension **Claude Code**.
- Accès à Claude : abonnement compatible ou clé API.
- Git, configuré avec votre nom et votre e-mail.
- Java : JDK 17+, Maven 3.8+, Extension Pack for Java. Python : Python 3.11+, extension Python. .NET : SDK .NET 8+, C# Dev Kit.

## Prérequis de connaissances

- Programmation dans le langage choisi, notions de tests unitaires, Git et ligne de commande.
- Atelier 7 : notions de REST (et de Spring Boot pour la version Java).
- Atelier 3 : bases de l'OWASP Top 10.

## Comment utiliser le dépôt

1. Dans VS Code, cliquez sur **Terminal > New Terminal**, puis clonez le dépôt :

```bash
git clone https://github.com/mheni/DEV_AUG_C_C.git
cd DEV_AUG_C_C
```

2. Ouvrez le dossier du parcours choisi et lisez son `00-README.md`.
3. Suivez les ateliers dans l'ordre : l'Atelier 8 réutilise les sous-agents des Ateliers 2 et 3.
4. Pour chaque atelier, créez un projet de travail séparé hors de ce dépôt.

## Principes de travail

- Claude **propose**, vous **décidez** : lisez chaque diff avant de l'accepter.
- Faites un commit Git avant chaque étape importante.
- Ne saisissez jamais de secrets réels dans un prompt ou un fichier versionné.
- Chaque participant avance à son propre rythme.

## Droits d'auteur

Ce dépôt et l'ensemble de son contenu sont la propriété de **DR.Ing.Maher HENI**. Toute reproduction, diffusion ou modification, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite.
