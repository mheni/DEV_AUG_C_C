# Atelier 1 - Réaliser et tester le diagramme de classes de la bibliothèque (Java)

## Objectifs

- Partir d'un **diagramme de classes complet** et le transformer en projet Java qui fonctionne.
- Utiliser Claude Code étape par étape : analyse en mode plan, création des classes, tests à chaque étape.
- Mettre en œuvre l'héritage, les interfaces, la composition, l'injection de dépendances et les énumérations.
- Écrire des tests unitaires, des tests paramétrés, des tests avec mocks et un scénario de bout en bout.
- Comparer le code final au diagramme et relever les écarts.

## Le diagramme

Le fichier `diagramme_classes_bibliotheque.png` est fourni avec cet atelier. Il représente 17 classes et interfaces et 3 énumérations, avec leurs relations.

![Diagramme de classes de la bibliothèque](diagramme_classes_bibliotheque.png)

### Description du diagramme

| Classe | Attributs | Méthodes |
|--------|-----------|----------|
| `Author` | `id`, `name`, `birthYear` | `getBooks()` |
| `Category` | `code`, `label` | `getBooks()` |
| `Book` | `isbn`, `title`, `publicationYear` | `addAuthor(author)`, `availableCopies()` |
| `BookCopy` | `copyId`, `status` | `markBorrowed()`, `markReturned()`, `markLost()` |
| `Member (abstraite)` | `id`, `name`, `email`, `type` | `maxLoans()`, `unpaidFines()` |
| `StudentMember` | `school` | `maxLoans()` |
| `PremiumMember` | `subscriptionEnd` | `maxLoans()` |
| `Loan` | `id`, `borrowedAt`, `dueDate`, `returnedAt`, `status` | `renew()`, `isOverdue()`, `close()` |
| `Reservation` | `id`, `createdAt`, `active` | `cancel()`, `fulfill(copy)` |
| `Fine` | `id`, `amount`, `paid` | `pay()` |
| `LoanPolicy` | `maxLoans`, `loanDays`, `maxRenewals` | `canBorrow(member)`, `dueDate(from)` |
| `FineCalculator (interface)` | - | `compute(daysLate)` |
| `StandardFineCalculator` | `ratePerDay`, `cap` | `compute(daysLate)` |
| `Notifier (interface)` | - | `send(member, message)` |
| `EmailNotifier` | `smtpHost` | `send(member, message)` |
| `Librarian` | `id`, `name` | `addCopy(book)`, `removeCopy(copyId)`, `collectFine(fine)` |
| `Library` | `name` | `addBook(book)`, `registerMember(member)`, `borrow(isbn, memberId)`, `giveBack(copyId)`, `search(criteria)` |

**Énumérations :** `MembershipType` (REGULAR, STUDENT, PREMIUM), `LoanStatus` (ACTIVE, RETURNED, OVERDUE, LOST), `CopyStatus` (AVAILABLE, BORROWED, RESERVED, LOST).

**Relations principales :**
- un `Book` a un ou plusieurs `Author`, appartient à une `Category` et possède des `BookCopy` (composition) ;
- `StudentMember` et `PremiumMember` héritent de `Member` ;
- un `Member` emprunte via des `Loan` ; un `BookCopy` est concerné par des `Loan` ; un `Loan` peut produire une `Fine` ;
- `StandardFineCalculator` implémente l'interface `FineCalculator` ; `EmailNotifier` implémente l'interface de notification ;
- `Library` agrège les livres et les membres, applique une `LoanPolicy` ; `Librarian` travaille dans une `Library`.

### Règles métier à respecter

- **Politique de prêt** : prêt de 14 jours, 2 renouvellements au maximum.
- **Limites d'emprunts** selon le membre : `RegularMember` 3, `StudentMember` 5, `PremiumMember` 10.
- **Emprunt** : le livre doit exister, un exemplaire doit être disponible, le membre ne doit pas avoir atteint sa limite ni avoir d'amende impayée.
- **Retour** : l'emprunt est clos ; en cas de retard, une amende est calculée (0,20 par jour de retard, plafonnée à 10,00) ; si une réservation est active sur le livre, l'exemplaire passe à `RESERVED` et le premier membre en attente est prévenu par le `Notifier`.
- **Renouvellement** : refusé si l'emprunt est en retard, si le maximum de renouvellements est atteint ou si une réservation est active sur le livre.
- **Réservation** : possible seulement si aucun exemplaire n'est disponible ; une seule réservation active par membre et par livre.
- **Temps** : `Library` reçoit une horloge injectée pour que les tests puissent simuler des dates.

**Écarts volontaires avec le diagramme** (à traiter dans la partie 9) : le diagramme ne montre pas `RegularMember` ni la méthode `reserve` de `Library`, pourtant nécessaires pour appliquer les règles ci-dessus.

## Partie 1 - Créer le projet

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir library-management
cd library-management
git init
mkdir -p src/main/java/com/example/library
mkdir -p src/test/java/com/example/library
mkdir docs
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Envoyez à Claude :

```text
Crée un pom.xml Maven pour un projet Java 17 (groupId com.example, artifactId library-management)
avec junit-jupiter 5.10.1, mockito-core et mockito-junit-jupiter 5.8.0, assertj-core 3.24.2 (scope test),
le plugin maven-surefire-plugin 3.2.2 et le plugin jacoco-maven-plugin pour la couverture.
Crée aussi un .gitignore adapté à Maven.
```

## Partie 2 - Donner du contexte à Claude

1. Dans la zone de saisie de Claude Code, tapez `/init` puis validez : Claude crée `CLAUDE.md`.
2. Ouvrez `CLAUDE.md` et complétez-le :

```markdown
# Conventions
- Java 17, Maven, JUnit 5, Mockito.
- Packages : com.example.library.model, .policy, .service, .notification.
- Types immuables quand c'est possible (records, final).
- Toute classe publique a une Javadoc.
- Horloge injectée (java.time.Clock) : ne jamais appeler LocalDate.now() sans Clock.
- Commande de tests : mvn clean test
```

3. Copiez le fichier `diagramme_classes_bibliotheque.png` dans le dossier `docs/` du projet (glisser-déposer dans l'explorateur de VS Code).
4. Organisation conseillée du code :

```text
src/main/java/com/example/library/
  model/        Author, Category, Book, BookCopy, Member, RegularMember, StudentMember, PremiumMember,
                Loan, Reservation, Fine, enums
  policy/       LoanPolicy, FineCalculator, StandardFineCalculator
  notification/ Notifier, EmailNotifier
  service/      Library, Librarian
src/test/java/com/example/library/   un fichier <Classe>Test par classe + LibraryScenarioTest
```

**Fonctionnalité : CLAUDE.md.** Claude relit ce fichier à chaque session : vos conventions s'appliquent à toutes les étapes suivantes.

## Partie 3 - Analyser le diagramme en mode plan

1. Dans le panneau Claude Code, basculez en **mode plan** avec le sélecteur de mode : Claude propose sans rien modifier.
2. Envoyez :

```text
Lis @docs/diagramme_classes_bibliotheque.png et le fichier CLAUDE.md. Liste les classes, interfaces et énumérations, leurs relations
(héritage, implémentation, composition, agrégation, dépendance) et propose un ordre de construction, des classes les plus indépendantes
vers les plus dépendantes. Pour chaque étape, indique les tests à écrire.
```

3. Comparez le plan à l'ordre proposé dans les parties suivantes, ajustez-le si besoin, puis approuvez.
4. Repassez en mode normal.

**Fonctionnalité : le mode plan.** C'est le bon réglage pour réfléchir à l'architecture avant d'écrire du code.

**Fonctionnalité : lecture d'image avec `@`.** Tapez `@docs/` dans la zone de saisie puis choisissez le fichier PNG : Claude le lit comme contexte.

## Partie 4 - Énumérations et catalogue

```text
Crée les énumérations MembershipType, LoanStatus et CopyStatus, puis les classes Author, Category, Book et BookCopy
d'après @docs/diagramme_classes_bibliotheque.png. Un Book possède une liste d'auteurs, une catégorie et une liste d'exemplaires ;
availableCopies() compte les exemplaires dont le statut est AVAILABLE. BookCopy a les méthodes de changement de statut
(refuse un emprunt si l'exemplaire n'est pas AVAILABLE). Exceptions : IllegalArgumentException (donnée invalide ou introuvable) et IllegalStateException (opération interdite dans l'état courant).
```

Puis les tests :

```text
Écris les tests JUnit 5 de ces classes : création valide et invalide, availableCopies() avec 0, 1 et plusieurs exemplaires,
transitions de statut autorisées et interdites. Utilise `@ParameterizedTest` avec `@CsvSource` et `@EnumSource` pour les statuts. Exécute mvn clean test et corrige les échecs.
```

Points de contrôle :
- [ ] `mvn clean test` réussit.
- [ ] Chaque transition de statut interdite est testée.

## Partie 5 - Hiérarchie des membres

```text
Crée la classe abstraite Member, et RegularMember, StudentMember, PremiumMember.
maxLoans() est polymorphe : 3 pour Regular, 5 pour Student, 10 pour Premium.
Le type (MembershipType) est cohérent avec la sous-classe. Valide le nom et l'e-mail (non vides, e-mail contenant @).
```

```text
Écris les tests : limites d'emprunts de chaque sous-classe (`@ParameterizedTest` avec `@CsvSource` et `@EnumSource`), validation du nom et de l'e-mail,
et un test qui traite une liste de Member de types différents par polymorphisme.
```

**À comprendre :** un test qui parcourt une liste de `Member` sans connaître leur type exact montre l'intérêt de l'héritage et du polymorphisme.

## Partie 6 - Règles, amendes et emprunts

```text
Crée LoanPolicy (14 jours, 2 renouvellements), l'interface `FineCalculator`, StandardFineCalculator (0,20 par jour de retard, plafond 10,00),
Fine et Loan. Loan a une date d'emprunt, une échéance, une date de retour et un statut ;
renew() prolonge l'échéance de 14 jours (refus si en retard ou si 2 renouvellements déjà faits) ;
isOverdue() compare l'échéance à une date passée en paramètre ; close() enregistre le retour.
Utilise des types monétaires adaptés à Java et évite les erreurs d'arrondi.
```

```text
Écris les tests : échéance à 14 jours, renouvellement autorisé puis refusé au troisième, emprunt en retard,
calcul d'amende avec `@ParameterizedTest` avec `@CsvSource` et `@EnumSource` (0, 1, 10, 100 jours de retard : attendu 0, 0,20, 2,00, 10,00 à cause du plafond),
paiement d'une amende. Exécute mvn clean test.
```

Vérifiez à la main le plafond : 100 jours de retard donnent 10,00 et non 20,00.

## Partie 7 - Notifications et réservations

```text
Crée l'interface de notification (méthode send), EmailNotifier (affichage simulé, aucun envoi réel) et Reservation
(active, annulable, satisfaite par un exemplaire). Le Notifier est injecté là où il est utilisé.
```

```text
Écris les tests avec Mockito (`@Mock`, `when`, `verify`) : le notifier est un mock ; vérifie qu'il est appelé une fois avec le bon membre
quand une réservation est satisfaite, et qu'il n'est jamais appelé dans les autres cas. Exécute mvn clean test.
```

**À comprendre :** le mock remplace l'envoi réel et permet de vérifier les interactions.

## Partie 8 - Library et Librarian

```text
Crée Library et Librarian. Library reçoit par le constructeur une LoanPolicy, un FineCalculator, un Notifier et `java.time.Clock` (`Clock.fixed(...)` dans les tests).
Méthodes : addBook, registerMember, borrow(isbn, memberId), giveBack(copyId), search(criteria), reserve(isbn, memberId).
Applique toutes les règles métier de l'énoncé. Librarian ajoute et retire des exemplaires et encaisse les amendes.
```

Tests :

```text
Écris les tests de Library avec un `Clock` modifiable (par exemple une petite classe `MutableClock` dans les tests) :
- emprunt valide, livre inconnu, aucun exemplaire disponible, limite atteinte, amende impayée ;
- retour dans les temps, retour en retard avec amende, retour avec réservation active (notification envoyée) ;
- renouvellement refusé quand une réservation existe ;
- réservation refusée si un exemplaire est disponible, ou si le membre a déjà une réservation active sur ce livre.
Utilise des mocks pour le Notifier. Exécute mvn clean test.
```

## Partie 9 - Scénario de bout en bout et couverture

```text
Écris un test de scénario complet : une bibliothèque avec 3 livres et 2 exemplaires pour l'un d'eux, un membre Student et un Premium.
Le Student emprunte les deux exemplaires, le Premium réserve, le Student rend un exemplaire en retard de 5 jours (amende de 1,00),
le Premium est notifié, puis emprunte. Vérifie les statuts, les amendes et le nombre d'exemplaires disponibles à chaque étape.
```

Mesurez la couverture. **Terminal > New Terminal**, puis :

```bash
mvn clean verify
```

Le rapport JaCoCo se trouve dans `target/site/jacoco/index.html`. Ouvrez-le dans le navigateur.

```text
Voici le rapport de couverture. Identifie les branches non couvertes et ajoute les tests manquants, en priorité sur les règles métier.
```

## Partie 10 - Comparer le code au diagramme

1. Passez en **mode plan** puis envoyez :

```text
Compare le code de src avec @docs/diagramme_classes_bibliotheque.png : classes manquantes ou en trop, attributs et méthodes différents, relations non respectées.
Présente les écarts dans un tableau. Signale en particulier RegularMember et la méthode reserve de Library.
```

2. Repassez en mode normal, puis :

```text
Mets à jour la description du diagramme dans docs/DIAGRAMME.md (liste des classes, relations, écarts justifiés) d'après le code final.
```

## Partie 11 - Application de démonstration et commit

```text
Crée une petite application de démonstration (LibraryApp ou équivalent) qui rejoue le scénario de la partie 9 et affiche chaque étape.
```

Exécutez-la dans le terminal :

```bash
mvn -q compile exec:java -Dexec.mainClass="com.example.library.LibraryApp"
```

```text
Propose un message de commit clair et exécute git add et git commit (sans target).
```

## Points de contrôle finaux

- [ ] `mvn clean test` réussit : tests unitaires, paramétrés, avec mocks et scénario complet.
- [ ] Chaque classe du diagramme existe, avec ses relations.
- [ ] `RegularMember` et `reserve` sont ajoutés et justifiés.
- [ ] Les règles métier sont couvertes par des tests (limites, retards, amendes, réservations).
- [ ] `docs/DIAGRAMME.md` reflète le code final.

## Pour aller plus loin

- Ajouter une classe `Report` qui produit le palmarès des livres les plus empruntés.
- Remplacer le stockage en mémoire par une interface `Repository` et deux implémentations (mémoire, fichier JSON).
- Ajouter un second `FineCalculator` (par exemple une amende progressive) et le choisir par configuration.
- Dessiner vous-même le diagramme mis à jour et le comparer à celui fourni.
