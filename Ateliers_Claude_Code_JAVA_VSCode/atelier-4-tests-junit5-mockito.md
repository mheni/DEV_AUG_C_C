# Atelier 4 - Tests unitaires JUnit 5 et Mockito avec Claude Code

## Objectifs

- Générer des tests JUnit 5 clairs et maintenables.
- Créer des tests paramétrés et des tests avec Mockito.
- Utiliser le **mode plan** pour valider une approche avant toute modification.

## Concept clé : le mode plan

En **mode plan**, Claude analyse et propose un plan **sans modifier** de fichiers. Vous le lisez, l'ajustez, puis l'approuvez pour qu'il l'exécute. Activez-le avec le sélecteur de mode de permission du panneau Claude Code (ou `Shift+Tab` pour changer de mode).

## Scénario

Service de prix e-commerce : taxe par pays (FR 20 %, BE 21 %, DE 19 %), réduction par type de client (REGULAR 0 %, PREMIUM 10 %, VIP 20 %), livraison par distance (moins de 50 km : 5, moins de 200 km : 15, sinon 30).

## Partie 1 - Projet

```bash
mkdir pricing-service-tests && cd pricing-service-tests && git init && code .
```

```text
Crée un projet Maven Java 17 avec junit-jupiter 5.10.1, mockito-core et mockito-junit-jupiter 5.8.0,
assertj-core 3.24.2 (scope test) et maven-surefire-plugin 3.2.2.
```

## Partie 2 - Classes métier

```text
Crée l'enum CustomerType (REGULAR, PREMIUM, VIP) et la classe PricingService (package com.example.pricing) avec :
calculateTax(amount, country), calculateDiscount(amount, type), calculateShippingCost(distance), calculateFinalPrice(basePrice, country, type, distance).
Lève IllegalArgumentException pour null, distance négative et pays inconnu.
Le prix final = (prix - réduction) + taxe sur le prix réduit + livraison.
```

## Partie 3 - Planifier en mode plan

Passez en **mode plan** et demandez :

```text
Propose un plan de tests JUnit 5 complet pour PricingService : cas nominaux par pays, par type de client,
par tranche de distance, cas d'erreur, et un scénario de prix final complet. Indique quels tests seront paramétrés.
```

Lisez le plan, demandez des ajustements si besoin, puis approuvez.

## Partie 4 - Tests de base

```text
Implémente le plan : PricingServiceTest avec @BeforeEach, @DisplayName et des assertions assertEquals avec delta.
Lance mvn clean test et corrige les échecs.
```

Vérifiez à la main un cas : 100, FR, PREMIUM, 100 km donne (100 - 10) + 18 + 15 = 123.

## Partie 5 - Tests paramétrés

```text
Crée PricingServiceParameterizedTest avec @ParameterizedTest : @CsvSource pour les pays,
@EnumSource pour les types de clients, @ValueSource pour les distances (y compris 49.9, 50, 199.9, 200).
Explique en commentaire ce que chaque source de données apporte.
```

**À comprendre :** les tests paramétrés suppriment la duplication et rendent les valeurs limites explicites.

## Partie 6 - Mockito

```text
Introduis une interface TaxRateProvider (getTaxRate(String country)) injectée dans PricingService par le constructeur.
Adapte calculateTax pour l'utiliser et crée PricingServiceWithMockTest avec @ExtendWith(MockitoExtension.class),
@Mock, when(...).thenReturn(...), verify(...) et verifyNoMoreInteractions.
```

**À comprendre :** le mock isole le service de sa dépendance ; `verify` contrôle les interactions.

## Partie 7 - Boucle de correction

Si un test échoue, collez la sortie dans la conversation :

```text
Voici l'échec de test. Explique la cause et dis-moi s'il faut corriger le test ou le code, puis applique la correction.
```

## Points de contrôle

- [ ] Les trois classes de tests s'exécutent avec `mvn clean test`.
- [ ] Vous avez utilisé le mode plan avant de générer.
- [ ] Les valeurs limites de distance sont couvertes.

## Pour aller plus loin

- Tests des arrondis, regroupement avec `@Nested`, `@Timeout`, mesure de couverture.
