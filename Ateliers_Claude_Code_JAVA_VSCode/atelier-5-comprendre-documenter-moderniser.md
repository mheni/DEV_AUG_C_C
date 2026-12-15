# Atelier 5 - Comprendre, documenter et moderniser un module Java

## Objectifs

- Utiliser Claude Code pour explorer un code legacy.
- Générer Javadoc, README et synthèse d'architecture.
- Refactorer par petites étapes et sécuriser avec des tests.
- Utiliser les **checkpoints** pour revenir en arrière.

## Concepts

- **Exploration** : Claude lit et cherche dans le dépôt (lecture de fichiers, recherche) pour répondre sans que vous ayez à copier du code.
- **Checkpoints** : Claude Code conserve des points de restauration des modifications de la session ; la commande `/rewind` permet de revenir à un état antérieur. Ils complètent Git sans le remplacer : committez quand même.

## Partie 1 - Créer le module legacy

```bash
mkdir copilot-legacy-java-lab && cd copilot-legacy-java-lab && git init && code .
```

```text
Génère un projet Maven (artifactId legacy-order-service, Java 17, JUnit 5) avec, dans com.example.legacy :
- Order (id, customerId, amount BigDecimal, status String, createdAt) avec getters et setters ;
- OrderService avec createOrder (valide customerId et montant positif, statut CREATED, statut REVIEW si montant > 1000),
  findOrdersByCustomer, cancelOrder (erreur si déjà annulée ou expédiée).
Volontairement : aucune Javadoc, statuts en chaînes, validations mêlées à la logique.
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
Ajoute une Javadoc complète à toutes les méthodes publiques d'OrderService et à la classe Order
(paramètres, retour, exceptions, règles métier). Ne change aucun comportement.
```

```text
Crée un README.md technique : contexte, opérations principales, contraintes et règles métier.
```

**À contrôler :** relisez la Javadoc pour vérifier qu'elle décrit le code réel et non une version idéalisée.

## Partie 4 - Filet de sécurité par les tests

```text
Avant tout refactoring, génère OrderServiceTest (JUnit 5) : création valide, montant nul ou négatif,
customerId vide ou null, statut REVIEW au-dessus de 1000, recherche par client, annulation valide et invalide.
Exécute mvn test.
```

Committez les tests : ils garantissent que le comportement est préservé.

## Partie 5 - Refactoring

Passez en **mode plan** :

```text
Analyse OrderService et propose un plan de refactoring : points nuisant à la lisibilité,
améliorations (méthode de validation extraite, enum OrderStatus à la place des chaînes), risques.
```

Approuvez, puis demandez l'exécution étape par étape :

```text
Applique le plan en deux étapes : (1) extraire validateCreateOrderInput, (2) remplacer les statuts par un enum OrderStatus.
Relance mvn test après chaque étape.
```

## Partie 6 - Utiliser le retour arrière

Demandez volontairement un changement ambitieux :

```text
Remplace les setters d'Order par un objet immuable (record).
```

Si le résultat ne vous convient pas, tapez `/rewind` et choisissez le point de restauration antérieur. Vérifiez avec `git status` et `git diff`.

## Partie 7 - Bilan

Discutez : où Claude a-t-il apporté le plus (compréhension, documentation, tests, refactoring) ? Où faut-il rester vigilant (règles métier, sécurité, performance) ?

## Points de contrôle

- [ ] `ARCHITECTURE.md`, `README.md` et la Javadoc sont présents.
- [ ] Les tests passent avant et après refactoring.
- [ ] Vous avez utilisé `/rewind` au moins une fois.
