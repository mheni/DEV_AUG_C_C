# Atelier 4 - Tests xUnit et mocks avec Claude Code

## Objectifs

- Écrire des tests xUnit clairs et maintenables.
- Utiliser `[Theory]`, `[InlineData]` et les mocks avec NSubstitute.
- Utiliser le **mode plan** pour valider une approche avant toute modification.

## Concept clé : le mode plan

En **mode plan**, Claude analyse et propose un plan **sans modifier** de fichiers. Vous le lisez, l'ajustez, puis l'approuvez pour qu'il l'exécute. Activez-le avec le sélecteur de mode de permission du panneau Claude Code.

## Scénario

Service de prix e-commerce : taxe par pays (FR 20 %, BE 21 %, DE 19 %), réduction par type de client (Regular 0 %, Premium 10 %, Vip 20 %), livraison par distance (moins de 50 km : 5, moins de 200 km : 15, sinon 30).

## Partie 1 - Projet

1. Dans VS Code, cliquez sur **Terminal > New Terminal** (ou `Ctrl+ù` / `` Ctrl+` ``). Dans le nouveau terminal, tapez :

```bash
mkdir PricingServiceTests
cd PricingServiceTests
git init
dotnet new sln -n PricingServiceTests
dotnet new classlib -n Pricing -o src/Pricing
dotnet new xunit -n Pricing.Tests -o tests/Pricing.Tests
dotnet sln add src/Pricing tests/Pricing.Tests
dotnet add tests/Pricing.Tests reference src/Pricing
dotnet add tests/Pricing.Tests package NSubstitute
code .
```

2. Dans la nouvelle fenêtre, supprimez les fichiers d'exemple avec Claude :

```text
Supprime Class1.cs et UnitTest1.cs puis vérifie avec dotnet build.
```

## Partie 2 - Code métier

```text
Crée dans src/Pricing : l'enum CustomerType (Regular, Premium, Vip) et la classe PricingService avec
CalculateTax(amount, country), CalculateDiscount(amount, type), CalculateShippingCost(distance),
CalculateFinalPrice(basePrice, country, type, distance).
Lève ArgumentException pour un pays null ou inconnu et ArgumentOutOfRangeException pour une distance négative.
Prix final = (prix - réduction) + taxe sur le prix réduit + livraison.
```

## Partie 3 - Planifier en mode plan

1. Dans le panneau Claude Code, basculez en **mode plan** avec le sélecteur de mode.
2. Envoyez :

```text
Propose un plan de tests xUnit complet pour PricingService : cas nominaux par pays, par type de client, par tranche de distance,
cas d'erreur, scénario de prix final. Indique quels tests utiliseront [Theory].
```

3. Lisez, ajustez, puis approuvez le plan.

## Partie 4 - Tests de base

```text
Implémente le plan dans tests/Pricing.Tests/PricingServiceTests.cs avec [Fact], Assert.Equal (avec précision pour les décimaux)
et Assert.Throws. Exécute dotnet test et corrige les échecs.
```

Vérifiez à la main un cas : 100, FR, Premium, 100 km donne (100 - 10) + 18 + 15 = 123.

## Partie 5 - Tests paramétrés

```text
Ajoute des tests avec [Theory] : [InlineData] pour plusieurs pays, [MemberData] pour tous les types de clients,
et plusieurs distances dont 49.9, 50, 199.9 et 200.
```

**À comprendre :** `[Theory]` exécute la même logique sur plusieurs jeux de données et rend les valeurs limites explicites.

## Partie 6 - Mocks avec NSubstitute

```text
Introduis l'interface ITaxRateProvider (double GetTaxRate(string country)) injectée dans PricingService par le constructeur.
Adapte CalculateTax. Écris des tests avec NSubstitute : Substitute.For<ITaxRateProvider>(), Returns(...),
Received(1) et DidNotReceive().
```

**À comprendre :** le mock isole le service de sa dépendance ; `Received` contrôle les interactions.

## Partie 7 - Boucle de correction

Pour relancer vous-même : **Terminal > New Terminal**, puis `dotnet test`. En cas d'échec, collez la sortie dans Claude :

```text
Voici l'échec de test. Explique la cause, dis-moi s'il faut corriger le test ou le code, puis applique la correction.
```

## Points de contrôle

- [ ] Tests de base, paramétrés et avec mocks passent avec `dotnet test`.
- [ ] Vous avez utilisé le mode plan avant d'écrire les tests.
- [ ] Les valeurs limites de distance sont couvertes.

## Pour aller plus loin

- Couverture de code avec `dotnet test --collect:"XPlat Code Coverage"`.
- Arrondis avec `decimal`, regroupement des tests par classes imbriquées.
