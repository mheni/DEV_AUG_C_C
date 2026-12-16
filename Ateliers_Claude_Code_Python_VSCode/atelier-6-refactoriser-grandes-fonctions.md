# Atelier 6 - Refactoriser les grandes fonctions (Python)

## Objectifs

- Identifier une fonction qui viole le principe de responsabilité unique.
- La décomposer en fonctions cohérentes avec Claude Code.
- Préserver le comportement grâce à des tests de caractérisation.

## Concepts

- **Plan puis exécution** : le mode plan fait proposer la décomposition avant toute écriture.
- **Test de caractérisation** : test qui fige le comportement actuel avant de refactorer.

## Scénario

`generate_report(...)` fait tout : validation, récupération des données, filtrage, statistiques, formatage, écriture d'un fichier, envoi d'e-mail simulé.

## Partie 1 - Code de départ

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir refactor-large-functions
cd refactor-large-functions
git init
python -m venv .venv
source .venv/bin/activate
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Envoyez à Claude :

```text
Crée un projet Python (pyproject.toml, dépendance optionnelle "dev" avec pytest, package src/reporting) avec le module report_generator.py
dont la fonction generate_report(report_type, start_date, end_date, output_dir) fait en une seule fois, sur environ 150 lignes :
validation (types SALES, INVENTORY, CUSTOMER), données simulées par type (liste de dictionnaires),
filtrage par date, statistiques (total, moyenne, min, max, écart-type), formatage texte, écriture dans un fichier,
affichage d'un e-mail simulé. Fonction volontairement monolithique, avec duplication dans les boucles.
```

4. Dans le terminal : `pip install -e ".[dev]"`

## Partie 2 - Analyser

Passez en **mode plan** :

```text
Analyse generate_report() :
1. Liste les responsabilités distinctes.
2. Propose une décomposition avec nom, paramètres, type de retour et responsabilité unique.
3. Indique l'ordre de refactoring recommandé et les risques.
```

## Partie 3 - Fixer le comportement

```text
Avant de refactorer, écris des tests de caractérisation pytest : pour chaque type, vérifie le contenu du rapport produit (fixture tmp_path pour le dossier de sortie) et les exceptions de validation. Exécute pytest -q.
```

## Partie 4 - Refactorer par étapes

Repassez en mode normal, puis :

```text
Refactorise generate_report en extrayant, une étape à la fois :
validate_inputs, fetch_data, filter_by_date, compute_statistics (retourne une dataclass ReportStatistics),
format_report, save_report, send_email_notification.
Utilise match/case ou un dictionnaire de stratégies à la place des if/elif répétés.
Après chaque extraction, lance pytest -q. generate_report doit devenir un orchestrateur court.
```

**À observer :** Claude exécute les tests entre les étapes et corrige avant de continuer en cas d'échec.

## Partie 5 - Supprimer la duplication

```text
L'extraction de la valeur d'un enregistrement est dupliquée dans les calculs. Centralise-la dans extract_value et calcule moyenne et écart-type avec le module statistics.
```

## Partie 6 - Tests des composants

```text
Ajoute des tests unitaires par responsabilité (validation, filtrage, statistiques, formatage) avec pytest et parametrize. Explique pourquoi des fonctions publiques de module sont plus simples à tester que des méthodes privées.
```

## Partie 7 - Comparaison avant et après

```text
Compare avant et après : longueur de la fonction principale, nombre de fonctions, complexité estimée, testabilité. Présente un tableau.
```

Relancez aussi les tests vous-même : **Terminal > New Terminal**, puis `pytest -q`.

## Points de contrôle

- [ ] `generate_report` n'enchaîne plus que les étapes.
- [ ] Les tests de caractérisation passent avant et après.
- [ ] Chaque élément extrait a une responsabilité unique et un nom explicite.

## Pour aller plus loin

- Pattern Strategy pour les types de rapports, constantes nommées, module `logging` à la place de `print`.
