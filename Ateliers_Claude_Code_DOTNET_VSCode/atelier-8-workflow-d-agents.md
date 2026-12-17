# Atelier 8 - Réaliser un workflow d'agents sur le projet bibliothèque (.NET)

## Objectifs

- Concevoir une chaîne d'agents spécialisés : spécification, implémentation, tests, revue de sécurité, revue finale.
- Faire travailler ces agents sur un **vrai projet existant** : la bibliothèque construite dans l'Atelier 1 à partir du diagramme de classes.
- Orchestrer les agents depuis une **commande slash personnalisée**.
- Automatiser des contrôles avec des **hooks**.
- Garder le **diagramme de classes** et le code cohérents à chaque nouvelle fonctionnalité.

## Concepts

- **Workflow d'agents** : chaque agent a un rôle, des outils limités et un livrable. La conversation principale joue le rôle d'orchestrateur.
- **Sous-agents** : fichiers de `.claude/agents/` (Ateliers 2 et 3), chacun avec son propre contexte.
- **Commande slash personnalisée** : un fichier Markdown de `.claude/commands/` devient une commande `/nom`. `$ARGUMENTS` représente le texte saisi après la commande.
- **Hooks** : commandes exécutées automatiquement à des moments précis, configurées dans `.claude/settings.json`.
- **Non-régression** : le projet a déjà des tests (unitaires, paramétrés, avec mocks, scénario de bout en bout). Une nouvelle fonctionnalité n'est terminée que si **tous** ces tests passent encore.

## Ce qui change par rapport à la version précédente de l'atelier

| Avant | Maintenant |
|---|---|
| Fonctionnalité « frais de retard » | Les amendes existent déjà dans le projet (`StandardFineCalculator`, 0,20 par jour, plafond 10,00). La fonctionnalité devient le **rappel d'échéance**, une relation présente sur le diagramme (`Loan` → `Notifier`) mais jamais implémentée |
| Agents génériques | Agents qui connaissent le diagramme, les règles métier, les packages et les conventions du projet |
| Tests de la seule fonctionnalité | Tests de la fonctionnalité **et** suite complète de non-régression |
| Pas de suivi du diagramme | `docs/DIAGRAMME.md` est mis à jour et le reviewer contrôle l'écart avec le diagramme |
| Seconde évolution : remise pour les membres | Seconde évolution : **amende progressive**, un nouveau `FineCalculator` (piste « pour aller plus loin » de l'Atelier 1) |

## Scénario

```text
/feature <description>
   |
   v
spec-writer -> [validation] -> implementer -> unit-tester -> security-reviewer -> reviewer -> synthèse
(spécification)    (vous)        (code)     (tests + non-     (sécurité)       (conformité spec
                                              régression)                        et diagramme)
```

Fonctionnalité principale : **rappel d'échéance**. La bibliothèque prévient les membres dont un emprunt arrive à échéance, ou est déjà en retard, via le `Notifier` existant.

## Partie 1 - Préparer le projet

**Note :** l'Atelier 1 de référence est rédigé en Java. Votre version .NET suit le même diagramme, mais les noms de dossiers ou de méthodes peuvent différer légèrement (méthodes en PascalCase, par exemple `GiveBack`, projet de tests séparé). L'étape 5 ci-dessous fait relire le projet par Claude pour que les agents s'appuient sur votre code réel, pas sur les noms de cet énoncé.

1. Ouvrez le solution `LibraryManagement` de l'Atelier 1 : **File > Open Folder**.
2. Vérifiez que le point de départ est sain. **Terminal > New Terminal**, puis :

```bash
dotnet test
git status
```

Tous les tests doivent passer et il ne doit rester aucune modification non commitée. Sinon, corrigez ou committez avant de continuer : le workflow doit partir d'un état propre.

3. Créez une branche et les dossiers :

```bash
git checkout -b atelier-8-workflow
mkdir -p .claude/agents .claude/commands docs/specs
```

4. Vérifiez que le diagramme et sa description sont présents : `docs/diagramme_classes_bibliotheque.png` et `docs/DIAGRAMME.md` (créé en fin d'Atelier 1). Les agents s'en serviront comme référence.

5. Faites compléter `CLAUDE.md` pour que tous les agents partagent la même carte du projet :

```text
Explore le projet et ajoute à CLAUDE.md une section « Carte du projet » : packages et rôle de chaque classe,
règles métier de la bibliothèque (politique de prêt, limites par type de membre, amendes, réservations),
commande de compilation (dotnet build --nologo -v q), commande de tests (dotnet test), outils de test utilisés (la bibliothèque de mocks du projet (Moq ou NSubstitute), horloge de test).
Rappelle les règles : horloge injectée (l'horloge injectée dans `Library` (par exemple `TimeProvider`)), jamais `DateTime.Now` directement, montants en `decimal`.
Ne modifie aucun code.
```

Relisez la section produite : elle doit correspondre au code réel, pas au diagramme seul.

## Partie 2 - Adapter et créer les agents

### Adapter les agents des Ateliers 2 et 3

1. Copiez `unit-tester.md` (Atelier 2) et `security-reviewer.md` (Atelier 3) dans `.claude/agents/`.
2. Ces agents ont été écrits pour d'autres exercices. Adaptez-les au projet :

```text
Relis .claude/agents/unit-tester.md et .claude/agents/security-reviewer.md et adapte-les au projet bibliothèque, sans changer leur rôle ni leurs outils :
- unit-tester : utilise la bibliothèque de mocks du projet (Moq ou NSubstitute) pour le Notifier, l'horloge de test du projet pour les dates, des tests paramétrés pour les valeurs limites ;
  il exécute d'abord les tests de la fonctionnalité, puis toute la suite (dotnet test) pour la non-régression ;
- security-reviewer : en plus de ses contrôles habituels, vérifie la protection des données personnelles des membres (adresse e-mail, nom)
  dans les messages et les journaux.
Montre-moi les différences avant d'enregistrer.
```

### Créer les trois agents manquants

Dans l'explorateur VS Code, créez les trois fichiers suivants dans `.claude/agents/`.

`spec-writer.md` :

```markdown
---
name: spec-writer
description: Transforme une demande fonctionnelle sur la bibliothèque en spécification courte et testable. À utiliser en premier pour toute nouvelle fonctionnalité.
tools: Read, Grep, Glob, Write
---
Tu rédiges une spécification dans docs/specs/<nom>.md pour le projet bibliothèque.
Avant d'écrire, lis CLAUDE.md, docs/DIAGRAMME.md, le diagramme docs/diagramme_classes_bibliotheque.png
et les classes concernées.
La spécification contient : objectif, règles métier, cas limites, critères d'acceptation numérotés,
classes existantes réutilisées, classes ou méthodes publiques à ajouter, impact sur le diagramme.
Réutilise les classes et interfaces existantes (Notifier, FineCalculator, LoanPolicy, Clock…) plutôt que d'en créer de nouvelles.
Si la demande contredit une règle métier existante, signale-le en tête de spécification.
Tu ne modifies aucun code.
```

`implementer.md` :

```markdown
---
name: implementer
description: Implémente une fonctionnalité C# de la bibliothèque à partir d'une spécification existante dans docs/specs. À utiliser après spec-writer.
tools: Read, Grep, Glob, Edit, Write, Bash
---
Tu lis la spécification indiquée et tu implémentes uniquement ce qu'elle demande, en suivant CLAUDE.md :
bons packages, documentation XML sur tout élément public, montants en `decimal`, horloge injectée (jamais `DateTime.Now`),
dépendances reçues par le constructeur.
Tu compiles avec dotnet build --nologo -v q et tu résumes les fichiers modifiés.
Quand on te le demande en fin de workflow, tu mets à jour docs/DIAGRAMME.md (classes, méthodes, relations ajoutées).
Tu n'écris pas de tests.
```

`reviewer.md` :

```markdown
---
name: reviewer
description: Relecteur final de la bibliothèque. Compare les fichiers modifiés à la spécification et au diagramme, et signale les écarts. À utiliser avant de conclure une fonctionnalité.
tools: Read, Grep, Glob
---
Tu relis du code que tu n'as pas écrit.
1. Pour chaque critère d'acceptation de la spécification : est-il implémenté ? est-il testé ? Réponds dans un tableau.
2. Vérifie que les règles du projet sont respectées : horloge injectée, montants en `decimal`, documentation XML présente.
3. Vérifie que les règles métier existantes (prêt, limites, amendes, réservations) ne sont pas modifiées par effet de bord.
4. Liste les écarts entre le code et docs/DIAGRAMME.md (classe, méthode ou relation ajoutée mais non décrite).
Signale uniquement ce qui touche la correction ou la cohérence avec le diagramme. Ignore le style.
```

**Explication :** `spec-writer` écrit mais ne lance pas de commandes ; `reviewer` est en lecture seule ; `implementer` code mais ne teste pas. Cette séparation évite qu'un agent valide son propre travail. La nouveauté : chaque agent s'appuie sur le diagramme et sur `CLAUDE.md`, ce qui l'empêche de réinventer ce qui existe déjà (par exemple créer un deuxième système de notification).

Tapez `/agents` dans Claude Code : les cinq agents doivent être listés.

## Partie 3 - Commande d'orchestration

Créez `.claude/commands/feature.md` :

```markdown
---
description: Workflow complet sur la bibliothèque - spécification, implémentation, tests, sécurité, revue, diagramme
---
Réalise la fonctionnalité suivante dans le projet bibliothèque : $ARGUMENTS

Déroule ces étapes dans l'ordre, avec le sous-agent indiqué :
1. spec-writer : écrire la spécification dans docs/specs.
2. Montre-moi la spécification et attends ma validation avant de continuer.
3. implementer : implémenter la spécification.
4. unit-tester : écrire les tests de la fonctionnalité, les exécuter, puis exécuter toute la suite avec dotnet test.
5. Si des tests échouent, renvoie l'échec à implementer. Après 2 tours sans succès, arrête-toi et demande-moi une décision.
6. security-reviewer : relire les fichiers modifiés.
7. reviewer : comparer le code à la spécification et à docs/DIAGRAMME.md.
8. implementer : mettre à jour docs/DIAGRAMME.md si une classe, une méthode publique ou une relation a été ajoutée.
9. Termine par une synthèse : fichiers modifiés, nombre de tests (nouveaux et existants) et résultat,
   impact sur le diagramme, risques restants, points à décider.
Si une étape échoue, corrige ou demande-moi une décision avant de poursuivre. Ne committe rien.
```

**Explication :**
- L'étape 2 est un **point de validation humaine** : l'orchestrateur s'arrête et attend votre accord.
- L'étape 4 exige la **suite complète** : sur un projet existant, casser une règle déjà en place (par exemple le scénario de bout en bout de l'Atelier 1) est le risque principal.
- L'étape 5 limite la **boucle de correction**, pour éviter qu'un échec tourne en rond et consomme des tokens.
- L'étape 8 garde le **diagramme à jour**.

## Partie 4 - Exécuter le workflow : rappel d'échéance

Dans la zone de saisie de Claude Code, tapez :

```text
/feature Rappel d'échéance : ajouter à Library une méthode `SendDueReminders()` qui parcourt les emprunts actifs. Pour un emprunt dont l'échéance tombe dans 2 jours ou moins, le membre reçoit un rappel via le Notifier. Pour un emprunt en retard, il reçoit un avis de retard avec le montant de l'amende déjà due, calculé par le FineCalculator. Les emprunts rendus ou perdus sont ignorés. Un seul message par emprunt et par appel. La méthode renvoie le nombre de messages envoyés.
```

À chaque étape, observez quel sous-agent est appelé, quels outils il utilise et quel résumé revient dans la conversation principale.

**À la validation de la spécification**, vérifiez qu'elle couvre au moins ces cas limites, et faites-la compléter sinon :
- échéance aujourd'hui, dans 2 jours exactement, dans 3 jours ;
- emprunt en retard d'un jour, en retard au-delà du plafond d'amende (le montant affiché doit être 10,00) ;
- emprunt rendu, emprunt perdu ;
- membre qui a plusieurs emprunts : un message par emprunt.

Corrigez ensuite la spécification au moins une fois, par exemple : « le rappel part 3 jours avant l'échéance ». Observez que l'agent met à jour la spécification et que la suite du workflow utilise la nouvelle valeur.

**Pendant l'exécution, contrôlez :**
- l'implémentation utilise l'**horloge injectée** de `Library` : les tests doivent pouvoir simuler les dates ;
- l'amende de l'avis de retard vient du **`FineCalculator` existant**, sans recalcul dans `Library` ;
- les tests vérifient avec la bibliothèque de mocks du projet (Moq ou NSubstitute) que le `Notifier` est appelé **le bon nombre de fois avec le bon membre**, et **jamais** pour les emprunts rendus ;
- le test de scénario de l'Atelier 1 (le test de scénario complet) passe toujours.

**Vérifiez à la main un cas :** un emprunt en retard de 5 jours donne un avis de retard de 5 × 0,20 = **1,00**.

**Résultat attendu du security-reviewer :** il signale en général que `EmailNotifier` affiche l'adresse e-mail et le contenu des messages en clair, ce qui expose des données personnelles. Décidez si c'est acceptable pour une simulation ou s'il faut masquer l'adresse.

## Partie 5 - Hook de contrôle automatique

Créez `.claude/settings.json` :

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "dotnet build --nologo -v q || exit 2" }
        ]
      }
    ]
  }
}
```

**Explication :** un hook s'exécute automatiquement, sans que Claude ait à y penser. Ici, toute erreur de compilation est détectée dès la modification. `matcher` désigne les outils concernés (`Edit` et `Write`). `|| exit 2` renvoie le code de sortie 2 en cas d'erreur : c'est ce code qui transmet l'erreur à Claude pour qu'il la corrige immédiatement. Avec un autre code, l'erreur vous serait seulement affichée.

Relancez `/feature` sur une seconde évolution du projet :

```text
/feature Amende progressive : créer ProgressiveFineCalculator, une nouvelle implémentation de FineCalculator : 0,20 par jour pour les 7 premiers jours de retard, puis 0,50 par jour, avec un plafond de 10,00. StandardFineCalculator reste le calcul par défaut. Library continue de recevoir le calcul d'amende par son constructeur.
```

Observez le déclenchement du hook après chaque modification de fichier.

**Vérifiez à la main :**
- 10 jours de retard : 7 × 0,20 + 3 × 0,50 = 1,40 + 1,50 = **2,90** ;
- 30 jours de retard : 1,40 + 23 × 0,50 = 12,90, ramené au plafond : **10,00**.

**À comprendre :** cette évolution ne doit **pas** modifier `Library`. Grâce à l'interface `FineCalculator` et à l'injection par le constructeur prévues par le diagramme, ajouter un calcul revient à ajouter une classe. Si l'implementer modifie `Library`, le reviewer doit le signaler.

## Partie 6 - Évaluer et améliorer

- Quel agent a produit le résultat le plus utile ? Le moins utile ?
- Le spec-writer a-t-il bien réutilisé les classes existantes (`Notifier`, `FineCalculator`, l'horloge) au lieu d'en inventer ?
- Le reviewer a-t-il repéré les écarts avec le diagramme ?
- Les descriptions sont-elles assez précises pour une délégation correcte ?
- Faut-il un point de validation humaine supplémentaire, par exemple avant la mise à jour de `docs/DIAGRAMME.md` ?
- Quels outils faut-il retirer à chaque agent ?

```text
Relis .claude/agents/reviewer.md et propose une version plus précise : format de rapport, critères de gravité, liste des fichiers vérifiés, contrôle des règles métier de la bibliothèque.
```

Vérifiez enfin la cohérence avec le diagramme. Passez en **mode plan** :

```text
Compare le code actuel avec @docs/diagramme_classes_bibliotheque.png et docs/DIAGRAMME.md. Liste ce que les deux fonctionnalités ont ajouté
(méthode de rappel dans Library, ProgressiveFineCalculator, relation Loan → Notifier désormais implémentée) et vérifie que DIAGRAMME.md le décrit.
```

## Partie 7 - Partager le workflow

**Terminal > New Terminal**, puis :

```bash
dotnet test
git status
git add -A
git commit -m "Workflow d'agents sur la bibliothèque : rappel d'échéance et amende progressive"
```

Avant `git add -A`, vérifiez dans la sortie de `git status` qu'aucun fichier de compilation ne sera ajouté (le `.gitignore` de l'Atelier 1 doit les exclure).

Toute l'équipe retrouve le même workflow en clonant le dépôt. Les spécifications produites restent dans `docs/specs` : elles documentent le pourquoi de chaque fonctionnalité.

## Points de contrôle

- [ ] Le projet de l'Atelier 1 passait tous ses tests avant de commencer.
- [ ] `CLAUDE.md` contient la carte du projet.
- [ ] Cinq sous-agents visibles dans `/agents`, adaptés au projet bibliothèque.
- [ ] `/feature` enchaîne les étapes et s'arrête pour validation de la spécification.
- [ ] La méthode de rappel utilise l'horloge injectée, le `Notifier` et le `FineCalculator` existants.
- [ ] `ProgressiveFineCalculator` est ajouté sans modifier `Library`.
- [ ] Tous les tests passent, y compris ceux de l'Atelier 1 et le scénario de bout en bout.
- [ ] Le hook se déclenche après une modification de fichier.
- [ ] `docs/DIAGRAMME.md` décrit les ajouts.

## Pour aller plus loin

- Agent `doc-writer` qui met à jour le README et la documentation XML.
- Plusieurs agents de revue indépendants en parallèle, puis comparaison de leurs rapports.
- Fonctionnalité `Report` (palmarès des livres les plus empruntés) passée dans le même workflow.
- Brancher le serveur MCP de l'Atelier 7 pour créer automatiquement une tâche de suivi pour chaque risque restant.
- Faire redessiner le diagramme de classes à jour par Claude (en Mermaid), puis le comparer au PNG d'origine.
