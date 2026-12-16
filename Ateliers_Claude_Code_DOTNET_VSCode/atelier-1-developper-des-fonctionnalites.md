# Atelier 1 - Développer des fonctionnalités avec Claude Code (.NET)

## Objectifs

- Découvrir l'interface de Claude Code dans VS Code.
- Créer des classes C# et des tests xUnit à partir d'instructions en langage naturel.
- Maîtriser le cycle : demander, relire le diff, accepter ou refuser, exécuter.
- Donner du contexte durable à Claude avec `CLAUDE.md`.

## Scénario

Gestion de bibliothèque : une classe `Book`, une classe `Library` (ajout, recherche, emprunt, retour) et leurs tests.

## Partie 1 - Créer la solution

1. Dans VS Code, cliquez sur **Terminal > New Terminal** (ou `Ctrl+ù` / `` Ctrl+` ``). Dans le nouveau terminal, tapez :

```bash
mkdir LibraryManagement
cd LibraryManagement
git init
dotnet new sln -n LibraryManagement
dotnet new classlib -n Library -o src/Library
dotnet new xunit -n Library.Tests -o tests/Library.Tests
dotnet sln add src/Library tests/Library.Tests
dotnet add tests/Library.Tests reference src/Library
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Fermez l'ancienne.
3. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
4. Supprimez les fichiers d'exemple (`Class1.cs`, `UnitTest1.cs`) en envoyant à Claude :

```text
Supprime Class1.cs et UnitTest1.cs, puis vérifie que la solution compile avec dotnet build.
```

**Fonctionnalité : l'édition avec diff.** Claude affiche un **diff** (lignes ajoutées en vert, supprimées en rouge). Vous acceptez, refusez ou demandez une modification. Rien n'est écrit sans votre accord en mode de permission par défaut.

## Partie 2 - Contexte durable avec CLAUDE.md

1. Dans la zone de saisie de Claude Code, tapez `/init` puis validez.
2. Claude analyse la solution et crée `CLAUDE.md` à la racine.
3. Ouvrez ce fichier et complétez-le :

```markdown
# Conventions
- C# avec nullable activé, .NET 8 ou supérieur.
- Code dans src/Library, tests xUnit dans tests/Library.Tests.
- Commentaires de documentation XML sur les types et membres publics.
- Commande de tests : dotnet test
```

**Fonctionnalité : CLAUDE.md.** C'est la mémoire du projet : Claude le relit au début de chaque session.

## Partie 3 - La classe Book

Envoyez à Claude :

```text
Crée src/Library/Book.cs : une classe Book (namespace Library) avec Isbn, Title, Author, PublicationYear, IsBorrowed (false par défaut),
et des méthodes Borrow() et Return(). Ajoute les commentaires XML.
```

Relisez le diff puis cliquez sur **Accept**.

**Fonctionnalité : références de fichiers avec `@`.** Dans la zone de saisie, tapez `@Book` : une liste de fichiers apparaît ; sélectionnez-en un pour l'ajouter au contexte. Vous pouvez aussi sélectionner du code dans l'éditeur : Claude voit la sélection active.

## Partie 4 - La classe Library

```text
À partir de @src/Library/Book.cs, crée src/Library/LibraryService.cs avec la classe LibraryService :
AddBook (refuse null), FindByIsbn, FindByAuthor (insensible à la casse), BorrowBook, ReturnBook, TotalBooks, AvailableBooks.
Lève KeyNotFoundException si le livre est introuvable et InvalidOperationException si le livre est déjà emprunté
(ou n'est pas emprunté pour ReturnBook).
```

Points de contrôle :
- [ ] `FindByIsbn` renvoie le livre ou signale clairement son absence.
- [ ] Les exceptions correspondent aux cas décrits.

## Partie 5 - Tests et exécution

```text
Écris tests/Library.Tests/BookTests.cs et LibraryServiceTests.cs avec xUnit : constructeur, emprunt, retour, recherche par ISBN et par auteur,
exceptions (Assert.Throws), comptage des livres disponibles. Puis exécute dotnet test et corrige les échecs éventuels.
```

**Fonctionnalité : exécution de commandes.** Claude demande l'autorisation avant de lancer `dotnet test`. Cliquez sur **Allow** ; il lit la sortie, identifie les erreurs et propose des corrections. C'est la boucle clé : écrire, exécuter, corriger.

Vous pouvez aussi lancer les tests vous-même : **Terminal > New Terminal**, puis

```bash
dotnet test
```

## Partie 6 - Application console

1. Dans le terminal :

```bash
dotnet new console -n Library.App -o src/Library.App
dotnet sln add src/Library.App
dotnet add src/Library.App reference src/Library
```

2. Envoyez à Claude :

```text
Dans src/Library.App/Program.cs, ajoute 3 livres, emprunte-en un, retourne-le, puis affiche la recherche par auteur.
```

3. Exécutez :

```bash
dotnet run --project src/Library.App
```

## Partie 7 - Commit

```text
Crée un .gitignore adapté à .NET (dotnet new gitignore), puis propose un message de commit et exécute git add et git commit.
```

## Points de contrôle finaux

- [ ] `dotnet test` réussit.
- [ ] `CLAUDE.md` reflète vos conventions.
- [ ] Vous savez accepter, refuser et corriger un diff.

## Pour aller plus loin

- Classe `Member` et limite d'emprunts par membre.
- Système de réservation.
- `/clear` pour repartir d'un contexte vierge et vérifier que `CLAUDE.md` suffit à recadrer Claude.
