# Atelier 1 - Développer des fonctionnalités avec Claude Code (Python)

## Objectifs

- Découvrir l'interface de Claude Code dans VS Code.
- Générer des classes Python et des tests pytest à partir d'instructions en langage naturel.
- Comprendre le cycle : demander, relire le diff, accepter ou refuser, exécuter.
- Donner du contexte durable à Claude avec `CLAUDE.md`.

## Scénario

Gestion de bibliothèque : une classe `Book`, une classe `Library` (ajout, recherche, emprunt, retour) et leurs tests.

## Partie 1 - Créer le projet

```bash
mkdir library-management && cd library-management
git init
python -m venv .venv && source .venv/bin/activate
mkdir -p src/library tests
code .
```

Dans le panneau Claude Code :

```text
Crée un pyproject.toml minimal (nom library-management, Python >= 3.11, dépendance de développement pytest)
et les fichiers src/library/__init__.py et tests/__init__.py. Configure pytest pour trouver le dossier src (pythonpath).
Donne-moi ensuite la commande pour installer le projet en mode éditable avec ses dépendances de développement.
```

**Fonctionnalité : l'édition avec diff.** Claude propose la création des fichiers et affiche un **diff** (ajouts en vert, suppressions en rouge). Vous acceptez, refusez ou demandez une modification. Rien n'est écrit sans votre accord en mode de permission par défaut.

## Partie 2 - Contexte durable avec CLAUDE.md

Tapez `/init` : Claude analyse le projet et crée `CLAUDE.md` à la racine.

**Fonctionnalité : CLAUDE.md.** C'est la mémoire du projet : conventions, commandes, règles de style. Claude le relit au début de chaque session. Complétez-le :

```markdown
# Conventions
- Python 3.11+, annotations de type partout, docstrings au format Google.
- Code dans src/library, tests dans tests/ avec pytest.
- Formatage : PEP 8, lignes de 88 caractères maximum.
- Commande de tests : pytest -q
```

## Partie 3 - Générer la classe Book

```text
Crée src/library/book.py avec une dataclass Book : isbn, title, author, publication_year, is_borrowed (False par défaut),
et des méthodes borrow() et return_book(). Ajoute des docstrings et des annotations de type.
```

Relisez le diff puis acceptez.

**Fonctionnalité : références de fichiers avec `@`.** Tapez `@book` dans la zone de saisie : une liste de fichiers apparaît, sélectionnez-en un pour l'ajouter au contexte. Vous pouvez aussi sélectionner du code dans l'éditeur : Claude voit la sélection active.

## Partie 4 - Générer la classe Library

```text
À partir de @src/library/book.py, crée src/library/library.py avec la classe Library :
add_book (refuse None), find_by_isbn, find_by_author (insensible à la casse), borrow_book, return_book,
total_books, available_books. Lève ValueError si le livre est introuvable
et une exception personnalisée BookStateError si le livre est déjà emprunté (ou non emprunté pour return_book).
```

Points de contrôle :
- [ ] `find_by_isbn` renvoie le livre ou signale clairement son absence.
- [ ] Les exceptions correspondent aux cas décrits.

## Partie 5 - Tests et exécution

```text
Génère tests/test_book.py et tests/test_library.py avec pytest : constructeur, emprunt, retour, recherche par ISBN et par auteur,
exceptions (pytest.raises), comptage des livres disponibles. Puis exécute pytest -q et corrige les échecs éventuels.
```

**Fonctionnalité : exécution de commandes.** Claude demande l'autorisation avant de lancer `pytest`. Approuvez ; il lit la sortie, identifie les erreurs et propose des corrections. C'est la boucle clé : *écrire, exécuter, corriger*.

## Partie 6 - Programme de démonstration

```text
Crée src/library/__main__.py : ajoute 3 livres, en emprunte un, le retourne, affiche la recherche par auteur.
Donne-moi la commande pour l'exécuter (python -m library).
```

## Partie 7 - Commit

```text
Propose un message de commit clair pour ces changements et exécute git add et git commit (sans ajouter .venv : crée un .gitignore adapté).
```

## Points de contrôle finaux

- [ ] `pytest -q` passe.
- [ ] `CLAUDE.md` reflète vos conventions.
- [ ] Vous savez accepter, refuser et corriger un diff.

## Pour aller plus loin

- Classe `Member` et limite d'emprunts par membre.
- Système de réservation.
- Utiliser `/clear` pour repartir d'un contexte vierge et constater que `CLAUDE.md` suffit à recadrer Claude.
