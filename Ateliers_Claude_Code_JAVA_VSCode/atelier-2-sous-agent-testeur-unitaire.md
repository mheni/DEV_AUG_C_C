# Atelier 2 - Créer un sous-agent « Unit Tester »

## Objectifs

- Comprendre ce qu'est un **sous-agent** dans Claude Code.
- Créer un sous-agent spécialisé dans les tests unitaires JUnit 5.
- Lui déléguer l'analyse, la génération et l'exécution des tests.

## Concepts

Un **sous-agent** est un assistant spécialisé que Claude lance pour une tâche précise. Il possède son propre contexte, ses propres instructions et une liste d'outils autorisés. Il renvoie un résumé à la conversation principale, ce qui garde celle-ci lisible.

Un sous-agent est un fichier Markdown avec un en-tête YAML, placé dans :
- `.claude/agents/` : propre au projet (partageable via Git) ;
- `~/.claude/agents/` : disponible dans tous vos projets.

Champs de l'en-tête : `name` (obligatoire), `description` (obligatoire : Claude s'en sert pour décider quand déléguer), `tools` (facultatif : liste d'outils autorisés), `model` (facultatif). Le corps du fichier devient les instructions du sous-agent.

## Prérequis

Atelier 0 et Maven, JDK 17+, Git.

## Partie 1 - Projet de départ

```bash
mkdir unit-tester-lab && cd unit-tester-lab
git init
mvn archetype:generate -DgroupId=com.example -DartifactId=calculator-app \
  -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
cd calculator-app
code .
```

Dans le panneau Claude Code :

```text
Configure le pom.xml pour JUnit 5 (junit-jupiter 5.10.0) et maven-surefire-plugin 3.1.2 avec useModulePath=false.
Crée la classe Calculator (add, subtract, divide). divide lance IllegalArgumentException si le dénominateur vaut zéro.
```

## Partie 2 - Créer le sous-agent

Tapez `/agents` dans la zone de saisie pour ouvrir le gestionnaire de sous-agents, choisissez **Create new agent**, portée **Project**. Vous pouvez aussi créer le fichier à la main.

Créez `.claude/agents/unit-tester.md` :

```markdown
---
name: unit-tester
description: Spécialiste des tests unitaires Java. À utiliser après l'écriture ou la modification de code pour concevoir un plan de tests, générer des tests JUnit 5, les exécuter et expliquer les échecs.
tools: Read, Grep, Glob, Edit, Write, Bash
---
Tu es un agent QA méthodique spécialisé dans les tests unitaires Java avec JUnit 5.

Démarche :
1. Comprendre le code ciblé : responsabilités, entrées, sorties, erreurs possibles.
2. Proposer un plan de tests : cas nominaux, cas limites, erreurs, entrées invalides.
3. Générer les tests sous src/test/java, dans le même package, classes nommées <Classe>Test.
4. Exécuter mvn test, lire les échecs et les expliquer simplement.
5. Chercher les branches non couvertes et ajouter des tests ciblés.
6. Terminer par un rapport : composants testés, tests ajoutés, lacunes, recommandations.

Règles : tests déterministes et indépendants ; JUnit 5 uniquement ; ne modifie jamais le code de production sans l'expliquer.
```

**Explication champ par champ :**
- `description` : plus elle est précise (« À utiliser après... »), mieux Claude sait quand déléguer automatiquement.
- `tools` : liste blanche. Ici le sous-agent peut lire, modifier, écrire et lancer des commandes. Si vous omettez `tools`, il hérite de tous les outils.
- Le corps : c'est son *prompt système*, son comportement.

## Partie 3 - Utiliser le sous-agent

Deux façons de l'invoquer :

1. **Automatique** : formulez une demande qui correspond à la description.
2. **Explicite** : nommez-le.

```text
Utilise le sous-agent unit-tester pour analyser Calculator et proposer un plan de tests priorisé
(cas normaux, limites, erreurs).
```

Validez le plan, puis :

```text
Utilise unit-tester pour générer CalculatorTest d'après ce plan, exécuter mvn test et me faire le rapport.
```

**À observer :** la conversation principale reçoit un résumé ; le détail du travail (lectures, tentatives) reste dans le contexte du sous-agent.

## Partie 4 - Renforcer la robustesse

```text
Utilise unit-tester pour identifier les branches et cas limites couverts par aucun test (grands entiers, signes mixtes,
division entière) et ajouter les tests manquants. Relance mvn test.
```

## Points de contrôle

- [ ] `.claude/agents/unit-tester.md` existe et apparaît dans `/agents`.
- [ ] `CalculatorTest` contient des tests nominaux, limites et d'exception.
- [ ] Le rapport final liste les lacunes connues.

## Pour aller plus loin

- Restreindre les outils (retirer `Write`) et observer la différence de comportement.
- Créer la version « utilisateur » dans `~/.claude/agents/` pour la réutiliser dans d'autres projets.
