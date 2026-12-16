# Atelier 2 - Créer un sous-agent « Unit Tester » (.NET)

## Objectifs

- Comprendre ce qu'est un **sous-agent** dans Claude Code.
- Créer un sous-agent spécialisé dans les tests unitaires xUnit.
- Lui confier l'analyse, l'écriture et l'exécution des tests.

## Concepts

Un **sous-agent** est un assistant spécialisé que Claude lance pour une tâche précise. Il possède son propre contexte, ses instructions et une liste d'outils autorisés ; il renvoie un résumé à la conversation principale.

C'est un fichier Markdown avec un en-tête YAML, placé dans :
- `.claude/agents/` : propre au projet (partageable via Git) ;
- `~/.claude/agents/` : disponible dans tous vos projets.

Champs : `name` (obligatoire), `description` (obligatoire : Claude s'en sert pour décider de déléguer), `tools` (facultatif : liste blanche), `model` (facultatif). Le corps du fichier devient les instructions du sous-agent.

## Partie 1 - Projet de départ

1. Dans VS Code, cliquez sur **Terminal > New Terminal** (ou `Ctrl+ù` / `` Ctrl+` ``). Dans le nouveau terminal, tapez :

```bash
mkdir UnitTesterLab
cd UnitTesterLab
git init
dotnet new sln -n UnitTesterLab
dotnet new classlib -n CalculatorApp -o src/CalculatorApp
dotnet new xunit -n CalculatorApp.Tests -o tests/CalculatorApp.Tests
dotnet sln add src/CalculatorApp tests/CalculatorApp.Tests
dotnet add tests/CalculatorApp.Tests reference src/CalculatorApp
code .
```

2. Dans la nouvelle fenêtre, envoyez à Claude :

```text
Supprime les fichiers d'exemple. Crée la classe Calculator dans src/CalculatorApp avec Add, Subtract et Divide.
Divide lève ArgumentException si le dénominateur vaut zéro. Vérifie avec dotnet build.
```

## Partie 2 - Créer le sous-agent

1. Dans la zone de saisie de Claude Code, tapez `/agents` puis validez.
2. Cliquez sur **Create new agent**, choisissez la portée **Project**.
3. Ou créez le fichier à la main : dans l'explorateur de VS Code, créez le dossier `.claude/agents`, puis le fichier `unit-tester.md`.

Contenu de `.claude/agents/unit-tester.md` :

```markdown
---
name: unit-tester
description: Spécialiste des tests unitaires C#. À utiliser après l'écriture ou la modification de code pour concevoir un plan de tests, écrire des tests xUnit, les exécuter et expliquer les échecs.
tools: Read, Grep, Glob, Edit, Write, Bash
---
Tu es un agent QA méthodique spécialisé dans les tests unitaires C# avec xUnit.

Démarche :
1. Comprendre le code ciblé : responsabilités, entrées, sorties, erreurs possibles.
2. Proposer un plan de tests : cas nominaux, cas limites, erreurs, entrées invalides.
3. Écrire les tests dans le projet de tests, classes nommées <Classe>Tests, avec [Fact] et [Theory].
4. Exécuter dotnet test, lire les échecs et les expliquer simplement.
5. Chercher les branches non couvertes et ajouter des tests ciblés.
6. Terminer par un rapport : composants testés, tests ajoutés, lacunes, recommandations.

Règles : tests déterministes et indépendants ; Assert.Throws pour les exceptions ; ne modifie jamais le code de production sans l'expliquer.
```

**Explication champ par champ :**
- `description` : plus elle est précise (« À utiliser après... »), mieux Claude délègue automatiquement.
- `tools` : liste blanche. Si vous l'omettez, le sous-agent hérite de tous les outils.
- Le corps : son prompt système, c'est-à-dire son comportement.

## Partie 3 - Utiliser le sous-agent

Deux façons de l'invoquer : **automatique** (votre demande correspond à la description) ou **explicite** (vous le nommez).

```text
Utilise le sous-agent unit-tester pour analyser Calculator et proposer un plan de tests priorisé (cas normaux, limites, erreurs).
```

Validez le plan, puis :

```text
Utilise unit-tester pour écrire CalculatorTests d'après ce plan, exécuter dotnet test et me faire le rapport.
```

**À observer :** la conversation principale reçoit un résumé ; le détail du travail reste dans le contexte du sous-agent.

## Partie 4 - Renforcer la robustesse

```text
Utilise unit-tester pour identifier les cas limites couverts par aucun test (int.MaxValue, valeurs négatives, signes mixtes, division entière)
et ajouter les tests manquants avec [Theory] et [InlineData]. Relance dotnet test.
```

## Points de contrôle

- [ ] `unit-tester` apparaît dans `/agents`.
- [ ] `CalculatorTests` contient des tests nominaux, limites et d'exception.
- [ ] Le rapport final liste les lacunes connues.

## Pour aller plus loin

- Retirer `Write` de la liste d'outils et observer la différence.
- Placer le fichier dans `~/.claude/agents/` pour le réutiliser dans tous vos projets.
