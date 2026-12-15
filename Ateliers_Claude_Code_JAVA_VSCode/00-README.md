# Développement augmenté par l'IA - Ateliers Claude Code dans VS Code

**Auteur : DR.Ing.Maher HENI**

Ce parcours reprend les ateliers 1 à 7 des labs GitHub Copilot, réalisés avec **Claude Code** dans Visual Studio Code, et ajoute un **Atelier 8** consacré à la construction d'un workflow d'agents.

## Matériel et prérequis

- PC (Windows, macOS ou Linux) avec accès Internet.
- Visual Studio Code et l'extension **Claude Code** (Marketplace VS Code).
- Un accès à Claude : abonnement compatible ou clé API.
- JDK 17+, Maven 3.8+, Git, Extension Pack for Java.
- Connaissances de Java, Maven, JUnit 5 et Git. Spring Boot pour l'Atelier 7.

## Les ateliers

| N° | Atelier | Fonctionnalités Claude Code abordées |
|----|---------|--------------------------------------|
| 1 | Développer des fonctionnalités | Prompt, contexte `@`, diff, acceptation/refus, `CLAUDE.md` |
| 2 | Sous-agent testeur unitaire | Sous-agents (`.claude/agents/`), `/agents`, restriction d'outils |
| 3 | Sous-agent revue de sécurité | Sous-agent en lecture seule, délégation, rapport |
| 4 | Tests JUnit 5 et Mockito | Mode plan, itération sur échecs, tests paramétrés |
| 5 | Comprendre, documenter, moderniser | Exploration de code, documentation, checkpoints et retour arrière |
| 6 | Refactoriser les grandes fonctions | Plan puis exécution, refactoring par étapes sécurisé par les tests |
| 7 | Connecter une application Java via MCP | Serveur MCP, `claude mcp add`, `/mcp`, `.mcp.json` |
| 8 | Workflow d'agents | Orchestration de sous-agents, commande slash personnalisée, hooks |

## Principes à garder en tête

- Claude Code **propose**, vous **décidez** : lisez chaque diff avant de l'accepter.
- Faites un commit Git avant chaque étape importante pour pouvoir revenir en arrière.
- Ne mettez jamais de secrets réels dans un prompt ou dans un fichier versionné.
- Chaque participant avance à son propre rythme.

## Droits d'auteur

Ce support est la propriété de DR.Ing.Maher HENI. Toute reproduction, diffusion ou modification, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite. Le code généré par l'IA doit être utilisé dans le respect des licences applicables et des politiques de votre organisation.

## Atelier 0 recommandé : mise en route de Claude Code

1. Ouvrez VS Code, onglet **Extensions**, recherchez **Claude Code** et installez l'extension.
2. Ouvrez un dossier de projet : Claude Code travaille dans le dossier ouvert (le *workspace*).
3. Ouvrez le panneau Claude Code (icône dans la barre d'outils de l'éditeur ou palette de commandes `Ctrl+Shift+P`, puis recherche « Claude Code »).
4. Connectez-vous quand l'extension le demande.
5. Tapez `/` dans la zone de saisie : la liste des commandes s'affiche (`/init`, `/agents`, `/mcp`, `/clear`, `/compact`, etc.). C'est le point d'entrée de la plupart des fonctionnalités vues dans les ateliers.
6. Vérification : demandez « Explique la structure de ce dossier » dans un dossier non vide ; Claude doit lire les fichiers et répondre.
