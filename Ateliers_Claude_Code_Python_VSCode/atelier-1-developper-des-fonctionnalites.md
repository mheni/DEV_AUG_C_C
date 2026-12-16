# Atelier 1 - Développer des fonctionnalités avec Claude Code (Python)

## Objectifs

- Découvrir l'interface de Claude Code dans VS Code.
- Créer des classes Python et des tests pytest à partir d'instructions en langage naturel.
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
mkdir -p src/library tests
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Créez l'environnement virtuel (voir le README du parcours pour l'activation sous Windows) :

```bash
python -m venv .venv
source .venv/bin/activate
```

4. Envoyez à Claude :

```text
Crée un pyproject.toml (nom library-management, Python >= 3.11, dépendance optionnelle "dev" avec pytest)
et les fichiers src/library/__init__.py et tests/__init__.py. Configure pytest pour trouver le dossier src (pythonpath).
```

5. Dans le terminal, installez le projet :

```bash
pip install -e ".[dev]"
```

**Fonctionnalité : l'édition avec diff.** Claude affiche un **diff** (lignes ajoutées en vert, supprimées en rouge). Vous acceptez, refusez ou demandez une modification. Rien n'est écrit sans votre accord en mode de permission par défaut.

## Partie 2 - Contexte durable avec CLAUDE.md

1. Dans la zone de saisie de Claude Code, tapez `/init` puis validez.
2. Claude analyse le projet et crée `CLAUDE.md` à la racine.
3. Ouvrez ce fichier et complétez-le :

```markdown
# Conventions
- Python 3.11+, annotations de type partout, docstrings au format Google.
- Code dans src/library, tests dans tests/ avec pytest.
- Style PEP 8, lignes de 88 caractères maximum.
- Commande de tests : pytest -q
```

**Fonctionnalité : CLAUDE.md.** C'est la mémoire du projet : Claude le relit au début de chaque session.

## Partie 3 - La classe Book

```text
Crée src/library/book.py avec une dataclass Book : isbn, title, author, publication_year, is_borrowed (False par défaut),
et des méthodes borrow() et return_book(). Ajoute des docstrings et des annotations de type.
```

Relisez le diff puis cliquez sur **Accept**.

**Fonctionnalité : références de fichiers avec `@`.** Dans la zone de saisie, tapez `@book` : une liste de fichiers apparaît ; sélectionnez-en un pour l'ajouter au contexte. Vous pouvez aussi sélectionner du code dans l'éditeur : Claude voit la sélection active.

## Partie 4 - La classe Library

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
Écris tests/test_book.py et tests/test_library.py avec pytest : constructeur, emprunt, retour, recherche par ISBN et par auteur,
exceptions (pytest.raises), comptage des livres disponibles. Puis exécute pytest -q et corrige les échecs éventuels.
```

**Fonctionnalité : exécution de commandes.** Claude demande l'autorisation avant de lancer `pytest`. Cliquez sur **Allow** ; il lit la sortie, identifie les erreurs et propose des corrections. C'est la boucle clé : écrire, exécuter, corriger.

Vous pouvez aussi lancer les tests vous-même : **Terminal > New Terminal**, puis

```bash
pytest -q
```

## Partie 6 - Programme de démonstration

```text
Crée src/library/__main__.py : ajoute 3 livres, en emprunte un, le retourne, affiche la recherche par auteur.
```

Exécutez dans le terminal :

```bash
python -m library
```

## Partie 7 - Commit

```text
Crée un .gitignore adapté à Python (dont .venv), puis propose un message de commit et exécute git add et git commit.
```

## Points de contrôle finaux

- [ ] `pytest -q` réussit.
- [ ] `CLAUDE.md` reflète vos conventions.
- [ ] Vous savez accepter, refuser et corriger un diff.

## Pour aller plus loin

- Classe `Member` et limite d'emprunts par membre.
- Système de réservation.
- `/clear` pour repartir d'un contexte vierge et vérifier que `CLAUDE.md` suffit à recadrer Claude.
