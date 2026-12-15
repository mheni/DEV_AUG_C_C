# Développement augmenté par l'IA - Ateliers Claude Code (Python) dans VS Code

**Auteur : DR.Ing.Maher HENI**

Ce parcours propose 8 ateliers guidés avec **Claude Code** dans Visual Studio Code, sur le langage **Python**.

## Matériel et prérequis

- PC (Windows, macOS ou Linux) avec accès Internet.
- Visual Studio Code, extension **Claude Code** et extension **Python** (Microsoft).
- Un accès à Claude : abonnement compatible ou clé API.
- Python 3.11 ou supérieur, `pip`, `venv`, Git.
- Connaissances de Python (fonctions, classes, exceptions, modules), de Git et de la ligne de commande.

## Les ateliers

| N° | Atelier | Fonctionnalités Claude Code abordées |
|----|---------|--------------------------------------|
| 1 | Développer des fonctionnalités | Prompt, contexte `@`, diff, `CLAUDE.md`, `/init` |
| 2 | Sous-agent testeur unitaire | Sous-agents `.claude/agents/`, `/agents`, restriction d'outils |
| 3 | Sous-agent revue de sécurité | Sous-agent en lecture seule, rapport |
| 4 | Tests pytest et mocks | Mode plan, `parametrize`, fixtures, `unittest.mock` |
| 5 | Comprendre, documenter, moderniser | Exploration, docstrings, `/rewind` |
| 6 | Refactoriser les grandes fonctions | Plan puis exécution, tests de caractérisation |
| 7 | Serveur MCP Python | FastMCP, `claude mcp add`, `.mcp.json`, `/mcp` |
| 8 | Workflow d'agents | Orchestration de sous-agents, commande slash, hooks |

## Principes

- Claude Code **propose**, vous **décidez** : lisez chaque diff avant de l'accepter.
- Faites un commit Git avant chaque étape importante.
- Ne placez jamais de secrets réels dans un prompt ou un fichier versionné.
- Chaque participant avance à son propre rythme.

## Droits d'auteur

Ce support est la propriété de DR.Ing.Maher HENI. Toute reproduction, diffusion ou modification, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite. Le code généré par l'IA doit être utilisé dans le respect des licences applicables et des politiques de votre organisation.

## Atelier 0 : mise en route

1. Dans VS Code, onglet **Extensions**, installez **Claude Code** et **Python**.
2. Ouvrez un dossier de projet : Claude Code travaille dans le dossier ouvert (workspace).
3. Ouvrez le panneau Claude Code (icône de la barre d'outils de l'éditeur, ou palette `Ctrl+Shift+P` puis « Claude Code ») et connectez-vous.
4. Tapez `/` dans la zone de saisie : la liste des commandes s'affiche (`/init`, `/agents`, `/mcp`, `/clear`, `/rewind`...).
5. Vérifiez l'environnement :

```bash
python --version
git --version
```

6. Convention de tous les ateliers : un environnement virtuel par projet.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
python -m pip install --upgrade pip
```

Dans VS Code, sélectionnez cet interpréteur (palette, « Python: Select Interpreter »).
