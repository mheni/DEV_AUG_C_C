# Atelier 1 - Développer des fonctionnalités avec Claude Code

## Objectifs

- Découvrir l'interface de Claude Code dans VS Code.
- Générer des classes Java et des tests JUnit 5 à partir d'instructions en langage naturel.
- Comprendre le cycle : demander, relire le diff, accepter ou refuser, exécuter.
- Donner du contexte durable à Claude avec `CLAUDE.md`.

## Prérequis

Atelier 0 réalisé : JDK 17+, Maven, Git, VS Code avec l'extension Claude Code.

## Scénario

Vous construisez un système de gestion de bibliothèque : une classe `Book`, une classe `Library` (ajout, recherche, emprunt, retour) et leurs tests.

## Partie 1 - Créer le projet

```bash
mkdir library-management
cd library-management
git init
mkdir -p src/main/java/com/example/library src/test/java/com/example/library
code .
```

Dans VS Code, ouvrez le panneau Claude Code et envoyez :

```text
Crée un pom.xml Maven pour un projet Java 17 (groupId com.example, artifactId library-management)
avec junit-jupiter 5.10.1 en scope test et le plugin maven-surefire-plugin.
```

**Ce que vous observez - fonctionnalité : l'édition avec diff.** Claude propose la création du fichier et affiche un **diff** (lignes ajoutées en vert, supprimées en rouge). Vous pouvez accepter, refuser ou demander une modification. Rien n'est écrit sans votre accord tant que vous êtes en mode de permission par défaut.

## Partie 2 - Donner du contexte avec CLAUDE.md

Tapez `/init` dans la zone de saisie. Claude analyse le projet et crée un fichier `CLAUDE.md` à la racine.

**Fonctionnalité : CLAUDE.md.** C'est la mémoire du projet : conventions, commandes de build, règles de style. Claude le lit au début de chaque session. Complétez-le :

```markdown
# Conventions
- Java 17, Maven, JUnit 5.
- Packages sous com.example.library.
- Toute classe publique a une Javadoc.
- Commande de tests : mvn clean test
```

## Partie 3 - Générer la classe Book

Ouvrez le panneau Claude Code et envoyez :

```text
Crée la classe Book dans src/main/java/com/example/library avec : isbn, title, author,
publicationYear, isBorrowed (faux par défaut), les getters, borrow(), returnBook() et toString().
```

Relisez le diff puis acceptez.

**Fonctionnalité : références de fichiers avec `@`.** Dans la zone de saisie, tapez `@Book` : une liste de fichiers s'affiche, vous en sélectionnez un pour l'ajouter au contexte. Vous pouvez aussi sélectionner du code dans l'éditeur : Claude voit la sélection active.

## Partie 4 - Générer la classe Library

```text
À partir de @Book.java, crée la classe Library avec une liste de livres et les méthodes :
addBook (refuse null), findByIsbn, findByAuthor, borrowBook, returnBook, getTotalBooks, getAvailableBooks.
Lance IllegalArgumentException si le livre est introuvable et IllegalStateException
s'il est déjà emprunté (ou non emprunté pour returnBook).
```

Points de contrôle :
- [ ] `findByIsbn` renvoie bien le livre attendu ou signale son absence.
- [ ] Les exceptions correspondent aux cas décrits.

## Partie 5 - Générer et exécuter les tests

```text
Génère BookTest et LibraryTest en JUnit 5 sous src/test/java/com/example/library.
Couvre : constructeur, getters, emprunt, retour, recherche par ISBN et par auteur,
exceptions, comptage des livres disponibles. Puis lance mvn clean test et corrige les échecs éventuels.
```

**Fonctionnalité : exécution de commandes.** Claude demande l'autorisation avant d'exécuter `mvn clean test`. Approuvez ; il lit la sortie, identifie les erreurs et propose des corrections. C'est la boucle clé : *écrire, exécuter, corriger*.

## Partie 6 - Application de démonstration

```text
Crée LibraryApp avec une méthode main qui ajoute 3 livres, en emprunte un, le retourne,
et affiche les recherches par auteur. Donne-moi la commande pour l'exécuter.
```

## Partie 7 - Commit

```text
Prépare un message de commit clair pour ces changements et exécute git add et git commit.
```

## Points de contrôle finaux

- [ ] Les tests passent (`mvn clean test`).
- [ ] `CLAUDE.md` existe et reflète vos conventions.
- [ ] Vous savez accepter, refuser et corriger un diff.

## Pour aller plus loin

- Ajouter une classe `Member` et une limite d'emprunts par membre.
- Ajouter un système de réservation.
- Utiliser `/clear` pour repartir d'un contexte vierge et vérifier que `CLAUDE.md` suffit à recadrer Claude.
