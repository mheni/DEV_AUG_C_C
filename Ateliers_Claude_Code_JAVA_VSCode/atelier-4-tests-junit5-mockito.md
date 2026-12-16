# Atelier 4 - Tests JUnit 5 et Mockito avec Claude Code

## Objectifs

- Écrire des tests JUnit 5 clairs et maintenables.
- Utiliser `@ParameterizedTest` et Mockito.
- Utiliser le **mode plan** pour valider une approche avant toute modification.

## Concept clé : le mode plan

En **mode plan**, Claude analyse et propose un plan **sans modifier** de fichiers. Vous le lisez, l'ajustez, puis l'approuvez pour qu'il l'exécute. Activez-le avec le sélecteur de mode de permission du panneau Claude Code.

## Scénario

Service de prix e-commerce : taxe par pays (FR 20 %, BE 21 %, DE 19 %), réduction par type de client (REGULAR 0 %, PREMIUM 10 %, VIP 20 %), livraison par distance (moins de 50 km : 5, moins de 200 km : 15, sinon 30).

## Partie 1 - Projet

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir pricing-service-tests
cd pricing-service-tests
git init
mkdir -p src/main/java/com/example/pricing
mkdir -p src/test/java/com/example/pricing
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Envoyez à Claude :

```text
Crée un pom.xml Maven Java 17 avec junit-jupiter 5.10.1, mockito-core et mockito-junit-jupiter 5.8.0,
assertj-core 3.24.2 (scope test) et maven-surefire-plugin 3.2.2.
```

## Partie 2 - Code métier

```text
Crée dans com.example.pricing : l'enum CustomerType (REGULAR, PREMIUM, VIP) et la classe PricingService avec
calculateTax(amount, country), calculateDiscount(amount, type), calculateShippingCost(distance),
calculateFinalPrice(basePrice, country, type, distance).
Lève IllegalArgumentException pour null, distance négative et pays inconnu.
Prix final = (prix - réduction) + taxe sur le prix réduit + livraison.
```

## Partie 3 - Planifier en mode plan

1. Dans le panneau Claude Code, basculez en **mode plan** avec le sélecteur de mode.
2. Envoyez :

```text
Propose un plan de tests JUnit 5 complet pour PricingService : cas nominaux par pays, par type de client,
par tranche de distance, cas d'erreur, scénario de prix final. Indique quels tests seront paramétrés.
```

3. Lisez, ajustez, puis approuvez le plan.

## Partie 4 - Tests de base

```text
Implémente le plan dans PricingServiceTest avec @BeforeEach, @DisplayName et des assertions assertEquals avec delta.
Exécute mvn clean test et corrige les échecs.
```

Vérifiez à la main un cas : 100, FR, PREMIUM, 100 km donne (100 - 10) + 18 + 15 = 123.

## Partie 5 - Tests paramétrés

```text
Crée PricingServiceParameterizedTest avec @ParameterizedTest : @CsvSource pour les pays, @EnumSource pour les types de clients,
@ValueSource pour les distances dont 49.9, 50.0, 199.9 et 200.0.
```

**À comprendre :** les tests paramétrés exécutent la même logique sur plusieurs jeux de données et rendent les valeurs limites explicites.

## Partie 6 - Mockito

```text
Introduis l'interface TaxRateProvider (double getTaxRate(String country)) injectée dans PricingService par le constructeur.
Adapte calculateTax. Écris PricingServiceWithMockTest avec @ExtendWith(MockitoExtension.class), @Mock,
when(...).thenReturn(...), verify(...) et verifyNoMoreInteractions.
```

**À comprendre :** le mock isole le service de sa dépendance ; `verify` contrôle les interactions.

## Partie 7 - Boucle de correction

Pour relancer vous-même : **Terminal > New Terminal**, puis `mvn clean test`. En cas d'échec, collez la sortie dans Claude :

```text
Voici l'échec de test. Explique la cause, dis-moi s'il faut corriger le test ou le code, puis applique la correction.
```

## Points de contrôle

- [ ] Tests de base, paramétrés et avec mocks passent avec `mvn clean test`.
- [ ] Vous avez utilisé le mode plan avant d'écrire les tests.
- [ ] Les valeurs limites de distance sont couvertes.

## Pour aller plus loin

- Tests des arrondis, regroupement avec `@Nested`, `@Timeout`, mesure de couverture.
