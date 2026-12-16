# Atelier 3 - Créer un sous-agent « Security Review » (.NET)

## Objectifs

- Créer un sous-agent d'analyse de sécurité **en lecture seule**.
- Détecter secrets en dur, injection SQL, accès fichier non maîtrisé, sérialisation dangereuse et paquets NuGet vulnérables.
- Corriger de façon guidée et produire un rapport.

## Concept clé : la restriction d'outils

Un sous-agent limité à `Read, Grep, Glob` **ne peut pas modifier** le projet : la limite est appliquée par Claude Code, pas seulement demandée dans le prompt. C'est le bon réglage pour un relecteur : il constate, il ne corrige pas.

## Partie 1 - Projet volontairement vulnérable (usage pédagogique uniquement)

1. Dans VS Code, cliquez sur **Terminal > New Terminal** (ou `Ctrl+ù` / `` Ctrl+` ``). Dans le nouveau terminal, tapez :

```bash
mkdir SecurityReviewLab
cd SecurityReviewLab
git init
dotnet new console -n InsecureApp -o src/InsecureApp
cd src/InsecureApp
dotnet add package Microsoft.Data.Sqlite
dotnet add package Newtonsoft.Json --version 12.0.1
cd ../..
code .
```

2. Dans la nouvelle fenêtre, envoyez à Claude :

```text
Remplace Program.cs par une application de démonstration volontairement vulnérable, pour un exercice de revue :
- un mot de passe de base de données codé en dur,
- une requête SQL Microsoft.Data.Sqlite construite par concaténation avec args[0],
- une lecture de fichier à partir d'un chemin fourni par l'utilisateur sans validation,
- une désérialisation Newtonsoft.Json avec TypeNameHandling.All.
Ajoute en tête un commentaire : « Code volontairement vulnérable - exercice uniquement ».
```

3. Faites un commit : **Terminal > New Terminal**, puis

```bash
dotnet new gitignore
git add .
git commit -m "Application vulnérable de démonstration"
```

## Partie 2 - Créer le sous-agent

Créez `.claude/agents/security-reviewer.md` (explorateur VS Code, ou `/agents` puis **Create new agent**) :

```markdown
---
name: security-reviewer
description: Ingénieur AppSec. À utiliser pour relire du code C# et ses paquets NuGet et signaler vulnérabilités, secrets et mauvaises pratiques, avec niveau de risque et remédiation.
tools: Read, Grep, Glob
---
Tu es un ingénieur sécurité applicative intégré à l'équipe .NET. Tu analyses sans modifier.

Cherche en priorité :
- injections (SQL, commandes, Process.Start avec entrée utilisateur) ;
- path traversal et accès fichier basé sur une entrée utilisateur ;
- secrets codés en dur (mots de passe, clés, jetons, chaînes de connexion) ;
- désérialisation dangereuse (BinaryFormatter, TypeNameHandling autre que None) ;
- paquets NuGet anciens ou à vulnérabilités connues dans les fichiers .csproj ;
- validation des entrées et gestion des erreurs.

Format de réponse :
1. Synthèse de la posture de sécurité.
2. Constats par catégorie, avec fichier et ligne.
3. Niveau de risque (faible, moyen, élevé).
4. Remédiation concrète et bonne pratique associée (OWASP, moindre privilège, configuration par variables d'environnement ou User Secrets).
```

**Explication :** sans `Edit`, `Write` ni `Bash`, l'agent reste un relecteur.

## Partie 3 - Lancer la revue

```text
Utilise le sous-agent security-reviewer pour analyser tout le projet : code et fichiers .csproj.
Classe les constats par catégorie et par niveau de risque.
```

Résultat attendu : mot de passe en dur, injection SQL, accès fichier non validé, désérialisation dangereuse et paquet ancien.

## Partie 4 - Corriger dans la conversation principale

```text
Corrige Program.cs d'après le rapport :
- requête paramétrée (SqliteParameter, paramètre @name),
- mot de passe lu depuis une variable d'environnement,
- chemin de fichier restreint à un répertoire de base (Path.GetFullPath puis vérification du préfixe),
- TypeNameHandling.None.
Montre-moi le diff.
```

Relisez le diff avant de cliquer sur **Accept**.

Auditez ensuite les paquets. **Terminal > New Terminal**, puis :

```bash
dotnet list package --vulnerable --include-transitive
```

```text
Voici la sortie de dotnet list package --vulnerable. Explique les risques et propose des versions plus récentes de chaque paquet concerné.
```

## Partie 5 - Vérifier

```text
Relance security-reviewer sur le projet corrigé et compare avec le premier rapport.
```

## Partie 6 - Rapport final

```text
Rédige SECURITY_REPORT.md : posture globale, constats par catégorie, risque, remédiations et prochaines étapes
(audit NuGet en CI, analyseurs Roslyn de sécurité, détection de secrets).
```

## Points de contrôle

- [ ] Le sous-agent n'a aucun outil d'écriture.
- [ ] Les failles de code et le paquet ancien sont relevés.
- [ ] La seconde passe montre une amélioration.

## Pour aller plus loin

- Demander à `unit-tester` (Atelier 2) des tests de sécurité : validation des chemins, requêtes paramétrées, exceptions.
