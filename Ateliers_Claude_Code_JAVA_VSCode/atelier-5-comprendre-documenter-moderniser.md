# Atelier 5 - Comprendre, documenter et moderniser un module Java

## Objectifs

- Explorer un code existant avec Claude Code.
- Rédiger Javadoc, README et synthèse d'architecture.
- Refactorer par petites étapes, sécurisé par des tests.
- Utiliser les **checkpoints** pour revenir en arrière.

## Concepts

- **Exploration** : Claude lit et cherche dans le dépôt pour répondre sans que vous copiiez du code.
- **Checkpoints** : Claude Code conserve des points de restauration des modifications de la session ; `/rewind` permet de revenir à un état antérieur. Ils complètent Git sans le remplacer.

## Partie 1 - Créer le module existant

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir legacy-order-service
cd legacy-order-service
git init
mkdir -p src/main/java/com/example/legacy
mkdir -p src/test/java/com/example/legacy
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Envoyez à Claude :

```text
Crée un pom.xml Maven Java 17 avec JUnit 5, puis dans com.example.legacy :
- Order : id, customerId, amount (BigDecimal), status (String), createdAt, avec getters et setters ;
- OrderService : createOrder (valide customerId et montant positif, statut "CREATED", statut "REVIEW" si montant > 1000),
  findOrdersByCustomer, cancelOrder (erreur si déjà annulée ou expédiée).
Volontairement : aucune Javadoc, statuts en chaînes, validations mêlées à la logique.
```

5. Committez : **Terminal > New Terminal**, puis

```bash
git add .
git commit -m "Module existant"
```

## Partie 2 - Comprendre

```text
Explique OrderService : responsabilités principales, création, recherche, annulation, cas d'erreur possibles.
```

```text
Rédige ARCHITECTURE.md (5 à 8 lignes) : rôle du module, données manipulées, règles métier clés.
```

## Partie 3 - Documenter

```text
Ajoute une Javadoc complète à toutes les méthodes publiques d'OrderService et à la classe Order (paramètres, retour, exceptions, règles métier). Ne change aucun comportement.
```

```text
Crée un README.md technique : contexte, opérations principales, contraintes et règles métier, exemple d'utilisation.
```

**À contrôler :** la documentation doit décrire le code réel, pas une version idéalisée.

## Partie 4 - Filet de sécurité

```text
Avant tout refactoring, écris OrderServiceTest (JUnit 5) : création valide, montant nul ou négatif, customerId vide ou null, statut REVIEW au-dessus de 1000, recherche par client, annulation valide et invalide. Exécute mvn test.
```

Committez les tests avec `git add . && git commit -m "Tests"`.

## Partie 5 - Refactoring

1. Passez en **mode plan** puis envoyez :

```text
Analyse OrderService et propose un plan de refactoring : lisibilité, méthode de validation extraite, enum OrderStatus à la place des chaînes, risques.
```

2. Approuvez le plan, repassez en mode normal, puis :

```text
Applique le plan en deux étapes : (1) extraire validateCreateOrderInput, (2) introduire l'enum OrderStatus. Relance mvn test après chaque étape.
```

## Partie 6 - Retour arrière

```text
Remplace les setters d'Order par un objet immuable (record).
```

Si le résultat ne vous convient pas, tapez `/rewind` dans la zone de saisie et choisissez le point de restauration antérieur. Contrôlez avec `git status` et `git diff` dans le terminal, puis relancez `mvn test`.

## Partie 7 - Bilan

Où Claude a-t-il apporté le plus (compréhension, documentation, tests, refactoring) ? Où rester vigilant (règles métier, sécurité, performance) ?

## Points de contrôle

- [ ] `ARCHITECTURE.md`, `README.md` et la documentation du code sont présents.
- [ ] Les tests passent avant et après refactoring.
- [ ] Vous avez utilisé `/rewind` au moins une fois.
