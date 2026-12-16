# Atelier 6 - Refactoriser les grandes méthodes (Java)

## Objectifs

- Identifier une méthode qui viole le principe de responsabilité unique.
- La décomposer en méthodes cohérentes avec Claude Code.
- Préserver le comportement grâce à des tests de caractérisation.

## Concepts

- **Plan puis exécution** : le mode plan fait proposer la décomposition avant toute écriture.
- **Test de caractérisation** : test qui fige le comportement actuel avant de refactorer.

## Scénario

`generateReport(...)` fait tout : validation, récupération des données, filtrage, statistiques, formatage, écriture d'un fichier, envoi d'e-mail simulé.

## Partie 1 - Code de départ

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir refactor-large-functions
cd refactor-large-functions
git init
mkdir -p src/main/java/com/example/reporting
mkdir -p src/test/java/com/example/reporting
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Envoyez à Claude :

```text
Crée un pom.xml Maven Java 17 avec JUnit 5, puis la classe com.example.reporting.ReportGenerator
dont la méthode generateReport(String reportType, LocalDate startDate, LocalDate endDate) fait en une seule fois, sur environ 150 lignes :
validation (types SALES, INVENTORY, CUSTOMER), données simulées par type, filtrage par date,
statistiques (total, moyenne, min, max, écart-type), formatage texte, écriture dans un fichier
(dossier de sortie passé au constructeur), affichage d'un e-mail simulé. Méthode volontairement monolithique, avec duplication dans les boucles.
```

## Partie 2 - Analyser

Passez en **mode plan** :

```text
Analyse generateReport() :
1. Liste les responsabilités distinctes.
2. Propose une décomposition avec nom, paramètres, type de retour et responsabilité unique.
3. Indique l'ordre de refactoring recommandé et les risques.
```

## Partie 3 - Fixer le comportement

```text
Avant de refactorer, écris des tests de caractérisation JUnit 5 : pour chaque type, vérifie le contenu du rapport produit (dossier temporaire avec @TempDir) et les exceptions de validation. Exécute mvn test.
```

## Partie 4 - Refactorer par étapes

Repassez en mode normal, puis :

```text
Refactorise generateReport en extrayant, une étape à la fois :
validateInputs, fetchData, filterDataByDate, calculateStatistics (retourne un record ReportStatistics),
formatReport, saveToFile, sendEmailNotification.
Utilise des switch expressions à la place des if/else répétés.
Après chaque extraction, lance mvn test. generateReport doit devenir un orchestrateur court.
```

**À observer :** Claude exécute les tests entre les étapes et corrige avant de continuer en cas d'échec.

## Partie 5 - Supprimer la duplication

```text
L'extraction de la valeur d'un enregistrement est dupliquée dans les calculs. Centralise-la dans extractValue et calcule la variance avec les streams.
```

## Partie 6 - Tests des composants

```text
Ajoute des tests @Nested par responsabilité (validation, filtrage, statistiques, formatage). Rends package-private les méthodes à tester directement, sans reflection, et explique ce choix.
```

## Partie 7 - Comparaison avant et après

```text
Compare avant et après : longueur de la fonction principale, nombre de fonctions, complexité estimée, testabilité. Présente un tableau.
```

Relancez aussi les tests vous-même : **Terminal > New Terminal**, puis `mvn test`.

## Points de contrôle

- [ ] `generateReport` n'enchaîne plus que les étapes.
- [ ] Les tests de caractérisation passent avant et après.
- [ ] Chaque élément extrait a une responsabilité unique et un nom explicite.

## Pour aller plus loin

- Pattern Strategy pour les types de rapports, constantes nommées, logs SLF4J.
