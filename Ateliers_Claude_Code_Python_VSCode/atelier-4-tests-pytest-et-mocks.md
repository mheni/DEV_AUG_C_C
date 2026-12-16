# Atelier 4 - Tests pytest et mocks avec Claude Code

## Objectifs

- Écrire des tests pytest clairs et maintenables.
- Utiliser `parametrize`, les fixtures et `unittest.mock`.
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
python -m venv .venv
source .venv/bin/activate
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Envoyez à Claude :

```text
Crée un projet Python (pyproject.toml, dépendance optionnelle "dev" avec pytest et pytest-mock, pythonpath src)
avec le package src/pricing.
```

4. Dans le terminal :

```bash
pip install -e ".[dev]"
```

## Partie 2 - Code métier

```text
Crée src/pricing/service.py : une Enum CustomerType (REGULAR, PREMIUM, VIP) et une classe PricingService avec
calculate_tax(amount, country), calculate_discount(amount, customer_type), calculate_shipping_cost(distance),
calculate_final_price(base_price, country, customer_type, distance).
Lève ValueError pour None, distance négative et pays inconnu.
Prix final = (prix - réduction) + taxe sur le prix réduit + livraison.
```

## Partie 3 - Planifier en mode plan

1. Dans le panneau Claude Code, basculez en **mode plan** avec le sélecteur de mode.
2. Envoyez :

```text
Propose un plan de tests pytest complet pour PricingService : cas nominaux par pays, par type de client,
par tranche de distance, cas d'erreur, scénario de prix final. Indique quels tests seront paramétrés et quelles fixtures seront créées.
```

3. Lisez, ajustez, puis approuvez le plan.

## Partie 4 - Tests de base avec fixture

```text
Implémente le plan dans tests/test_service.py. Utilise une fixture pytest qui fournit une instance de PricingService,
pytest.raises pour les erreurs et pytest.approx pour les flottants. Exécute pytest -q et corrige les échecs.
```

Vérifiez à la main un cas : 100, FR, PREMIUM, 100 km donne (100 - 10) + 18 + 15 = 123.

**À comprendre :** une *fixture* prépare un objet réutilisable ; pytest l'injecte par le nom du paramètre.

## Partie 5 - Tests paramétrés

```text
Ajoute des tests avec @pytest.mark.parametrize : plusieurs pays, tous les types de clients (liste issue de l'Enum),
plusieurs distances dont 49.9, 50, 199.9 et 200, et plusieurs scénarios de prix final. Nomme les cas avec ids=.
```

**À comprendre :** `parametrize` exécute la même logique sur plusieurs jeux de données et rend les valeurs limites explicites.

## Partie 6 - Mocks

```text
Introduis une dépendance TaxRateProvider (classe avec get_tax_rate(country)) injectée dans PricingService par le constructeur.
Adapte calculate_tax. Écris des tests avec unittest.mock.Mock (ou la fixture mocker de pytest-mock) :
valeur de retour fixée, assert_called_once_with, et vérification qu'aucun autre appel n'a lieu.
```

**À comprendre :** le mock isole le service de sa dépendance ; les assertions sur les appels contrôlent les interactions.

## Partie 7 - Boucle de correction

Pour relancer vous-même : **Terminal > New Terminal**, puis `pytest -q`. En cas d'échec, collez la sortie dans Claude :

```text
Voici l'échec de test. Explique la cause, dis-moi s'il faut corriger le test ou le code, puis applique la correction.
```

## Points de contrôle

- [ ] Tests de base, paramétrés et avec mocks passent avec `pytest -q`.
- [ ] Vous avez utilisé le mode plan avant d'écrire les tests.
- [ ] Les valeurs limites de distance sont couvertes.

## Pour aller plus loin

- Mesurer la couverture avec `pytest --cov`, tester les arrondis (`Decimal`), tests de propriétés avec Hypothesis.
