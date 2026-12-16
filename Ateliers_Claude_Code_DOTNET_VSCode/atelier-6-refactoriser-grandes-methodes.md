# Atelier 6 - Refactoriser les grandes méthodes (C#)

## Objectifs

- Identifier une méthode qui viole le principe de responsabilité unique.
- La décomposer en méthodes cohérentes avec Claude Code.
- Préserver le comportement grâce à des tests de caractérisation.

## Concepts

- **Plan puis exécution** : le mode plan fait proposer la décomposition avant toute écriture.
- **Test de caractérisation** : test qui fige le comportement actuel avant de refactorer.

## Scénario

`ReportGenerator.GenerateReport(reportType, startDate, endDate)` fait tout : validation, récupération des données, filtrage, statistiques, formatage, écriture d'un fichier, envoi d'e-mail simulé.

## Partie 1 - Code de départ

1. Dans VS Code, cliquez sur **Terminal > New Terminal** (ou `Ctrl+ù` / `` Ctrl+` ``). Dans le nouveau terminal, tapez :

```bash
mkdir RefactorLargeMethods
cd RefactorLargeMethods
git init
dotnet new sln -n RefactorLargeMethods
dotnet new classlib -n Reporting -o src/Reporting
dotnet new xunit -n Reporting.Tests -o tests/Reporting.Tests
dotnet sln add src/Reporting tests/Reporting.Tests
dotnet add tests/Reporting.Tests reference src/Reporting
code .
```

2. Dans la nouvelle fenêtre, envoyez à Claude :

```text
Supprime les fichiers d'exemple et crée src/Reporting/ReportGenerator.cs avec une méthode GenerateReport(string reportType, DateOnly startDate, DateOnly endDate)
d'environ 150 lignes qui fait en une seule fois : validation (types SALES, INVENTORY, CUSTOMER), données simulées par type,
filtrage par date, statistiques (total, moyenne, min, max, écart-type), formatage texte, écriture dans un fichier
(dossier de sortie passé au constructeur), affichage d'un e-mail simulé. Méthode volontairement monolithique, avec duplication dans les boucles.
```

## Partie 2 - Analyser

Passez en **mode plan** :

```text
Analyse GenerateReport() :
1. Liste les responsabilités distinctes.
2. Propose une décomposition en méthodes privées avec nom, paramètres, type de retour et responsabilité unique.
3. Indique l'ordre de refactoring recommandé et les risques.
```

## Partie 3 - Fixer le comportement

```text
Avant de refactorer, écris des tests de caractérisation xUnit : pour chaque type, vérifie le contenu du rapport produit
(dossier temporaire via Path.GetTempPath) et les exceptions de validation. Exécute dotnet test.
```

## Partie 4 - Refactorer par étapes

```text
Refactorise GenerateReport en extrayant, une étape à la fois :
ValidateInputs, FetchData, FilterByDate, ComputeStatistics (retourne un record ReportStatistics),
FormatReport, SaveReport, SendEmailNotification.
Utilise des switch expressions à la place des if/else répétés.
Après chaque extraction, lance dotnet test. GenerateReport doit devenir un orchestrateur court.
```

**À observer :** Claude exécute les tests entre les étapes et corrige avant de continuer en cas d'échec.

## Partie 5 - Supprimer la duplication

```text
L'extraction de la valeur d'un enregistrement est dupliquée dans les calculs. Centralise-la dans ExtractValue
et calcule total, moyenne, min, max et écart-type avec LINQ.
```

## Partie 6 - Tests des composants

```text
Ajoute des tests par responsabilité (validation, filtrage, statistiques, formatage) avec [Theory].
Rends internes les méthodes à tester directement et expose-les au projet de tests avec InternalsVisibleTo ; explique ce choix.
```

## Partie 7 - Comparaison avant et après

```text
Compare avant et après : longueur de la méthode principale, nombre de méthodes, complexité estimée, testabilité. Présente un tableau.
```

## Points de contrôle

- [ ] `GenerateReport` n'enchaîne plus que les étapes.
- [ ] Les tests de caractérisation passent avant et après.
- [ ] Chaque méthode extraite a une responsabilité unique et un nom explicite.

## Pour aller plus loin

- Pattern Strategy pour les types de rapports, constantes nommées, `ILogger` à la place de `Console.WriteLine`.
