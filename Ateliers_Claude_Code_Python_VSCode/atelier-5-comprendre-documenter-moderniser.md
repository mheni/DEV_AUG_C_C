# Atelier 5 - Comprendre, documenter et moderniser un module Python

## Objectifs

- Explorer un code legacy avec Claude Code.
- Générer docstrings, README et synthèse d'architecture.
- Refactorer par petites étapes, sécurisé par des tests.
- Utiliser les **checkpoints** pour revenir en arrière.

## Concepts

- **Exploration** : Claude lit et cherche dans le dépôt pour répondre sans que vous copiiez du code.
- **Checkpoints** : Claude Code conserve des points de restauration des modifications de la session ; `/rewind` permet de revenir à un état antérieur. Ils complètent Git sans le remplacer.

## Partie 1 - Créer le module legacy

```bash
mkdir legacy-order-service && cd legacy-order-service
git init
python -m venv .venv && source .venv/bin/activate
code .
```

```text
Génère un projet Python (pyproject.toml, pytest, package src/orders) contenant :
- order.py : classe Order (id, customer_id, amount, status en chaîne, created_at) avec attributs publics ;
- service.py : classe OrderService avec create_order (valide customer_id et montant positif, statut CREATED, statut REVIEW si montant > 1000),
  find_orders_by_customer, cancel_order (erreur si déjà annulée ou expédiée).
Volontairement : aucune docstring, aucune annotation de type, statuts en chaînes, validations mêlées à la logique.
```

Committez : `git add . && git commit -m "Module legacy"`.

## Partie 2 - Comprendre

```text
Explique OrderService : responsabilités principales, création, recherche, annulation, cas d'erreur possibles.
```

```text
Rédige ARCHITECTURE.md (5 à 8 lignes) : rôle du module, données manipulées, règles métier clés.
```

## Partie 3 - Documenter

```text
Ajoute des docstrings au format Google et des annotations de type à toutes les fonctions publiques et à la classe Order
(arguments, retour, exceptions, règles métier). Ne change aucun comportement.
```

```text
Crée un README.md technique : contexte, opérations principales, contraintes et règles métier, exemple d'utilisation.
```

**À contrôler :** la documentation doit décrire le code réel, pas une version idéalisée.

## Partie 4 - Filet de sécurité

```text
Avant tout refactoring, génère tests/test_service.py (pytest) : création valide, montant nul ou négatif, customer_id vide ou None,
statut REVIEW au-dessus de 1000, recherche par client, annulation valide et invalide. Exécute pytest -q.
```

Committez les tests.

## Partie 5 - Refactoring

**Mode plan** :

```text
Analyse OrderService et propose un plan de refactoring : lisibilité, fonction de validation extraite,
Enum OrderStatus à la place des chaînes, dataclass pour Order, risques.
```

Approuvez, puis :

```text
Applique le plan en trois étapes : (1) extraire _validate_create_order_input, (2) introduire l'Enum OrderStatus, (3) convertir Order en dataclass.
Relance pytest -q après chaque étape.
```

## Partie 6 - Retour arrière

```text
Rends Order immuable (dataclass frozen) et adapte le service en conséquence.
```

Si le résultat ne vous convient pas, tapez `/rewind` et choisissez le point de restauration antérieur. Contrôlez avec `git status` et `git diff`.

## Partie 7 - Bilan

Où Claude a-t-il apporté le plus (compréhension, documentation, tests, refactoring) ? Où rester vigilant (règles métier, sécurité, performance) ?

## Points de contrôle

- [ ] `ARCHITECTURE.md`, `README.md` et les docstrings sont présents.
- [ ] Les tests passent avant et après refactoring.
- [ ] Vous avez utilisé `/rewind` au moins une fois.
