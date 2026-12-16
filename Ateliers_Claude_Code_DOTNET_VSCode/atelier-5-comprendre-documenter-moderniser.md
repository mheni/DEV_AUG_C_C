# Atelier 5 - Comprendre, documenter et moderniser un module C#

## Objectifs

- Explorer un code existant avec Claude Code.
- Rédiger commentaires XML, README et synthèse d'architecture.
- Refactorer par petites étapes, sécurisé par des tests.
- Utiliser les **checkpoints** pour revenir en arrière.

## Concepts

- **Exploration** : Claude lit et cherche dans le dépôt pour répondre sans que vous copiiez du code.
- **Checkpoints** : Claude Code conserve des points de restauration des modifications de la session ; `/rewind` permet de revenir à un état antérieur. Ils complètent Git sans le remplacer.

## Partie 1 - Créer le module existant

1. Dans VS Code, cliquez sur **Terminal > New Terminal** (ou `Ctrl+ù` / `` Ctrl+` ``). Dans le nouveau terminal, tapez :

```bash
mkdir LegacyOrderService
cd LegacyOrderService
git init
dotnet new sln -n LegacyOrderService
dotnet new classlib -n Orders -o src/Orders
dotnet new xunit -n Orders.Tests -o tests/Orders.Tests
dotnet sln add src/Orders tests/Orders.Tests
dotnet add tests/Orders.Tests reference src/Orders
code .
```

2. Dans la nouvelle fenêtre, envoyez à Claude :

```text
Supprime les fichiers d'exemple, puis crée dans src/Orders :
- Order.cs : classe Order (Id, CustomerId, Amount decimal, Status string, CreatedAt) avec propriétés publiques modifiables ;
- OrderService.cs : CreateOrder (valide CustomerId et montant positif, statut "CREATED", statut "REVIEW" si montant > 1000),
  FindOrdersByCustomer, CancelOrder (erreur si déjà annulée ou expédiée).
Volontairement : aucun commentaire XML, statuts en chaînes, validations mêlées à la logique.
```

3. Committez : **Terminal > New Terminal**, puis

```bash
dotnet new gitignore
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
Ajoute des commentaires de documentation XML (summary, param, returns, exception) à tous les membres publics d'OrderService et d'Order.
Ne change aucun comportement.
```

```text
Crée un README.md technique : contexte, opérations principales, contraintes et règles métier, exemple d'utilisation.
```

**À contrôler :** la documentation doit décrire le code réel, pas une version idéalisée.

## Partie 4 - Filet de sécurité

```text
Avant tout refactoring, écris OrderServiceTests (xUnit) : création valide, montant nul ou négatif, CustomerId vide ou null,
statut REVIEW au-dessus de 1000, recherche par client, annulation valide et invalide. Exécute dotnet test.
```

Committez les tests avec `git add . && git commit -m "Tests"`.

## Partie 5 - Refactoring

1. Passez en **mode plan** puis envoyez :

```text
Analyse OrderService et propose un plan de refactoring : lisibilité, méthode de validation extraite,
enum OrderStatus à la place des chaînes, record pour Order, risques.
```

2. Approuvez le plan, repassez en mode normal, puis :

```text
Applique le plan en trois étapes : (1) extraire ValidateCreateOrderInput, (2) introduire l'enum OrderStatus, (3) convertir Order en record.
Relance dotnet test après chaque étape.
```

## Partie 6 - Retour arrière

```text
Rends Order immuable avec des propriétés init et adapte le service en conséquence.
```

Si le résultat ne vous convient pas, tapez `/rewind` dans la zone de saisie et choisissez le point de restauration antérieur. Contrôlez avec `git status` et `git diff` dans le terminal.

## Partie 7 - Bilan

Où Claude a-t-il apporté le plus (compréhension, documentation, tests, refactoring) ? Où rester vigilant (règles métier, sécurité, performance) ?

## Points de contrôle

- [ ] `ARCHITECTURE.md`, `README.md` et les commentaires XML sont présents.
- [ ] Les tests passent avant et après refactoring.
- [ ] Vous avez utilisé `/rewind` au moins une fois.
