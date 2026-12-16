# Développement augmenté par l'IA - Ateliers Claude Code avec Python dans VS Code

**Auteur : DR.Ing.Maher HENI**

Ce parcours comprend 8 ateliers guidés pour développer en **Python** avec **Claude Code** dans Visual Studio Code.

## Matériel et prérequis

- PC Windows, macOS ou Linux avec accès Internet.
- Visual Studio Code, extension **Claude Code** et **Python** (Microsoft).
- Un accès à Claude : abonnement compatible ou clé API.
- **Python 3.11** ou supérieur, `pip`, `venv`, Git.
- Connaissances de Python (fonctions, classes, exceptions, modules), de Git et de la ligne de commande.

## Les ateliers

| N° | Atelier | Fonctionnalités Claude Code abordées |
|----|---------|--------------------------------------|
| 1 | Développer des fonctionnalités | Prompt, diff, `CLAUDE.md`, `/init`, références `@` |
| 2 | Sous-agent testeur unitaire | Sous-agents `.claude/agents/`, `/agents`, restriction d'outils |
| 3 | Sous-agent revue de sécurité | Agent en lecture seule, rapport de sécurité |
| 4 | Tests pytest et mocks | Mode plan, tests paramétrés, mocks |
| 5 | Comprendre, documenter, moderniser | Exploration, documentation, `/rewind` |
| 6 | Refactoriser les grandes fonctions | Plan puis exécution, tests de caractérisation |
| 7 | Serveur MCP FastMCP | Serveur MCP, `claude mcp add`, `/mcp`, `.mcp.json` |
| 8 | Workflow d'agents | Orchestration, commande slash, hooks |

## Mise en route (à faire une seule fois)

### 1. Vérifier les outils

1. Cliquez sur **Terminal > New Terminal** dans la barre de menus de VS Code.
2. Dans le nouveau terminal, tapez les commandes suivantes, une par une, puis validez avec `Entrée` :

```bash
python --version
git --version
```

3. Chaque commande doit afficher un numéro de version. Sinon, installez le composant manquant.

### 2. Installer les extensions

1. Cliquez sur l'icône **Extensions** dans la barre latérale gauche (`Ctrl+Shift+X`).
2. Recherchez **Claude Code**, cliquez sur **Install**.
3. Recherchez **Python** (Microsoft), cliquez sur **Install**.

### 3. Environnement virtuel Python (à répéter pour chaque projet)

Dans chaque atelier, vous créerez un environnement virtuel dans le dossier du projet. Une fois dans le terminal, au dossier du projet :

```bash
python -m venv .venv
source .venv/bin/activate          # macOS / Linux
.venv\Scripts\activate             # Windows (PowerShell ou cmd)
python -m pip install --upgrade pip
```

Quand l'environnement est actif, le terminal affiche `(.venv)` au début de la ligne. Dans VS Code, appuyez sur `Ctrl+Shift+P`, tapez **Python: Select Interpreter** et choisissez l'interpréteur de `.venv`.

### 4. Ouvrir Claude Code

1. Ouvrez un dossier de travail avec **File > Open Folder**.
2. Ouvrez le panneau Claude Code (icône dans la barre d'outils de l'éditeur, ou `Ctrl+Shift+P` puis « Claude Code ») et connectez-vous.
3. Dans la zone de saisie, tapez `/` : la liste des commandes s'affiche (`/init`, `/agents`, `/mcp`, `/clear`, `/rewind`...).

## Consignes clés valables pour tous les ateliers

- Chaque atelier démarre par un **nouveau dossier** : créez-le dans le terminal, puis ouvrez-le avec `code .`.
- Quand une étape dit « tapez dans le terminal », utilisez **Terminal > New Terminal**, au dossier du projet.
- Quand une étape dit « envoyez à Claude », collez le texte dans la zone de saisie du panneau Claude Code, puis validez.
- Claude **propose**, vous **décidez** : lisez chaque diff avant de cliquer sur **Accept**.
- Faites un commit Git avant chaque étape importante pour pouvoir revenir en arrière.
- Ne saisissez jamais de secrets réels dans un prompt ou dans un fichier versionné.
- Chaque participant avance à son propre rythme.

## Droits d'auteur

Ce support est la propriété de DR.Ing.Maher HENI. Toute reproduction, diffusion ou modification, totale ou partielle, sans autorisation écrite préalable de l'auteur est interdite.
