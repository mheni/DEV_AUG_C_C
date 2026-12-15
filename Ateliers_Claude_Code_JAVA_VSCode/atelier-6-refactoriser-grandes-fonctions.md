# Atelier 6 - Refactoriser les grandes fonctions

## Objectifs

- Identifier une méthode qui viole le principe de responsabilité unique.
- La décomposer en méthodes cohérentes avec Claude Code.
- Conserver le comportement grâce à des tests de caractérisation.

## Concepts

- **Plan puis exécution** : le mode plan fait proposer la décomposition avant toute écriture.
- **Test de caractérisation** : un test qui fige le comportement actuel avant de refactorer.

## Scénario

`ReportGenerator.generateReport(type, début, fin)` fait tout : validation, récupération des données, filtrage, statistiques, formatage, écriture de fichier, envoi d'e-mail simulé.

## Partie 1 - Mettre en place le code legacy

```bash
mkdir refactor-large-functions && cd refactor-large-functions && git init && code .
```

```text
Crée un projet Maven Java 17 avec JUnit 5 et la classe com.example.reporting.ReportGenerator
dont la méthode generateReport(String reportType, LocalDate startDate, LocalDate endDate) fait en une seule méthode d'environ 150 lignes :
validation des paramètres (types SALES, INVENTORY, CUSTOMER), données simulées par type, filtrage par date,
statistiques (total, moyenne, min, max, écart-type), formatage texte, écriture dans un fichier, et affichage d'un e-mail simulé.
Le code est volontairement monolithique, avec duplication dans les boucles.
```

## Partie 2 - Analyser

Mode plan :

```text
Analyse generateReport() :
1. Liste les responsabilités distinctes.
2. Propose une décomposition en méthodes privées avec nom, paramètres, type de retour et responsabilité unique.
3. Indique l'ordre de refactoring recommandé et les risques.
```

## Partie 3 - Fixer le comportement

```text
Avant de refactorer, écris des tests de caractérisation : pour chaque type de rapport, vérifie le contenu du rapport produit
et les exceptions de validation. Si le fichier de sortie gêne les tests, propose la plus petite modification pour rendre le dossier de sortie configurable.
Exécute mvn test.
```

## Partie 4 - Refactorer par étapes

```text
Refactorise generateReport en extrayant, une étape à la fois :
validateInputs, fetchData, filterDataByDate, calculateStatistics (avec un record ReportStatistics),
formatReport, saveToFile, sendEmailNotification.
Utilise des switch expressions à la place des if/else répétés. Après chaque extraction, lance mvn test.
generateReport doit devenir un orchestrateur court.
```

**À observer :** Claude exécute les tests entre les étapes ; si l'un échoue, il corrige avant de continuer.

## Partie 5 - Supprimer la duplication

```text
La logique d'extraction de la valeur d'un enregistrement est dupliquée entre les calculs.
Centralise-la dans extractValue et calcule la variance avec les streams.
```

## Partie 6 - Tests des composants

```text
Ajoute des tests @Nested par responsabilité : validation, filtrage, statistiques, formatage.
Rends package-private les méthodes qui doivent être testées directement, sans reflection, et explique ce choix.
```

## Partie 7 - Comparer avant et après

```text
Compare avant et après : longueur de la méthode principale, nombre de méthodes, complexité estimée, testabilité.
Présente un tableau.
```

## Points de contrôle

- [ ] `generateReport` ne contient plus que l'enchaînement des étapes.
- [ ] Les tests de caractérisation passent avant et après.
- [ ] Chaque méthode extraite a une responsabilité unique et un nom explicite.

## Pour aller plus loin

- Pattern Strategy pour les types de rapports, constantes nommées à la place des valeurs magiques, logs SLF4J.
