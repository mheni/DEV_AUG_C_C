# Atelier 1 - Développer des fonctionnalités avec Claude Code (Java)

## Objectifs

- Découvrir l'interface de Claude Code dans VS Code.
- Créer des classes Java et des tests JUnit 5 à partir d'instructions en langage naturel.
- Maîtriser le cycle : demander, relire le diff, accepter ou refuser, exécuter.
- Donner du contexte durable à Claude avec `CLAUDE.md`.

## Scénario

Gestion de bibliothèque : une classe `Book`, une classe `Library` (ajout, recherche, emprunt, retour) et leurs tests.

## Partie 1 - Créer le projet

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir library-management
cd library-management
git init
mkdir -p src/main/java/com/example/library
mkdir -p src/test/java/com/example/library
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Envoyez à Claude :

```text
Crée un pom.xml Maven pour un projet Java 17 (groupId com.example, artifactId library-management)
avec junit-jupiter 5.10.1 en scope test et le plugin maven-surefire-plugin 3.2.2.
```

**Fonctionnalité : l'édition avec diff.** Claude affiche un **diff** (lignes ajoutées en vert, supprimées en rouge). Vous acceptez, refusez ou demandez une modification. Rien n'est écrit sans votre accord en mode de permission par défaut.

## Partie 2 - Contexte durable avec CLAUDE.md

1. Dans la zone de saisie de Claude Code, tapez `/init` puis validez.
2. Claude analyse le projet et crée `CLAUDE.md` à la racine.
3. Ouvrez ce fichier et complétez-le :

```markdown
# Conventions
- Java 17, Maven, JUnit 5.
- Packages sous com.example.library.
- Toute classe publique a une Javadoc.
- Commande de tests : mvn clean test
```

**Fonctionnalité : CLAUDE.md.** C'est la mémoire du projet : Claude le relit au début de chaque session.

## Partie 3 - La classe Book

```text
Crée la classe Book dans src/main/java/com/example/library avec : isbn, title, author,
publicationYear, isBorrowed (faux par défaut), les getters, borrow(), returnBook() et toString().
```

Relisez le diff puis cliquez sur **Accept**.

**Fonctionnalité : références de fichiers avec `@`.** Dans la zone de saisie, tapez `@Book` : une liste de fichiers apparaît ; sélectionnez-en un pour l'ajouter au contexte. Vous pouvez aussi sélectionner du code dans l'éditeur : Claude voit la sélection active.

## Partie 4 - La classe Library

```text
À partir de @Book.java, crée la classe Library avec une liste de livres et les méthodes :
addBook (refuse null), findByIsbn, findByAuthor, borrowBook, returnBook, getTotalBooks, getAvailableBooks.
Lève IllegalArgumentException si le livre est introuvable et IllegalStateException
s'il est déjà emprunté (ou non emprunté pour returnBook).
```

Points de contrôle :
- [ ] `findByIsbn` renvoie le livre ou signale clairement son absence.
- [ ] Les exceptions correspondent aux cas décrits.

## Partie 5 - Tests et exécution

```text
Écris BookTest et LibraryTest en JUnit 5 sous src/test/java/com/example/library : constructeur, emprunt, retour,
recherche par ISBN et par auteur, exceptions (assertThrows), comptage des livres disponibles.
Puis exécute mvn clean test et corrige les échecs éventuels.
```

**Fonctionnalité : exécution de commandes.** Claude demande l'autorisation avant de lancer `mvn clean test`. Cliquez sur **Allow** ; il lit la sortie, identifie les erreurs et propose des corrections. C'est la boucle clé : écrire, exécuter, corriger.

Vous pouvez aussi lancer les tests vous-même : **Terminal > New Terminal**, puis

```bash
mvn clean test
```

## Partie 6 - Application de démonstration

```text
Crée LibraryApp avec une méthode main qui ajoute 3 livres, en emprunte un, le retourne,
et affiche la recherche par auteur. Ajoute le plugin exec-maven-plugin au pom.xml pour pouvoir l'exécuter.
```

Exécutez dans le terminal :

```bash
mvn -q compile exec:java -Dexec.mainClass="com.example.library.LibraryApp"
```

## Partie 7 - Commit

```text
Crée un .gitignore adapté à Maven (dossier target), puis propose un message de commit et exécute git add et git commit.
```

## Points de contrôle finaux

- [ ] `mvn clean test` réussit.
- [ ] `CLAUDE.md` reflète vos conventions.
- [ ] Vous savez accepter, refuser et corriger un diff.

## Pour aller plus loin

- Classe `Member` et limite d'emprunts par membre.
- Système de réservation.
- `/clear` pour repartir d'un contexte vierge et vérifier que `CLAUDE.md` suffit à recadrer Claude.
