# Atelier 3 - Créer un sous-agent « Security Review » (Java)

## Objectifs

- Créer un sous-agent d'analyse de sécurité **en lecture seule**.
- Détecter secrets en dur, injection SQL, accès fichier non maîtrisé, désérialisation dangereuse et dépendances obsolètes.
- Corriger de façon guidée et produire un rapport.

## Concept clé : la restriction d'outils

Un sous-agent limité à `Read, Grep, Glob` **ne peut pas modifier** le projet : la limite est appliquée par Claude Code, pas seulement demandée dans le prompt. C'est le bon réglage pour un relecteur : il constate, il ne corrige pas.

## Partie 1 - Projet volontairement vulnérable (usage pédagogique uniquement)

1. Dans VS Code, cliquez sur **Terminal > New Terminal**. Dans le nouveau terminal, tapez :

```bash
mkdir security-review-lab
cd security-review-lab
git init
mvn archetype:generate -DgroupId=com.example -DartifactId=insecure-app -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
cd insecure-app
code .
```

2. Une nouvelle fenêtre VS Code s'ouvre sur le dossier. Cliquez sur **Terminal > New Terminal** : le terminal s'ouvre à la racine du projet.
3. Envoyez à Claude :

```text
Dans pom.xml, ajoute spring-web 5.2.0.RELEASE et commons-text 1.9 (volontairement anciens, pour un exercice de revue).
Remplace App.java par une classe de démonstration qui contient volontairement :
- un mot de passe de base de données codé en dur,
- une requête SQL construite par concaténation avec l'argument de la ligne de commande,
- une lecture de fichier à partir d'un chemin fourni par l'utilisateur sans validation.
Ajoute un commentaire en tête : « Code volontairement vulnérable - exercice uniquement ».
```

4. Faites un commit : **Terminal > New Terminal**, puis

```bash
git add .
git commit -m "Application vulnérable de démonstration"
```

## Partie 2 - Créer le sous-agent

Créez `.claude/agents/security-reviewer.md` : tapez `/agents` puis **Create new agent**, ou créez le fichier à la main dans l'explorateur de VS Code.

```markdown
---
name: security-reviewer
description: Ingénieur AppSec. À utiliser pour relire du code Java et ses dépendances et signaler vulnérabilités, secrets et mauvaises pratiques, avec niveau de risque et remédiation.
tools: Read, Grep, Glob
---
Tu es un ingénieur sécurité applicative intégré à l'équipe Java. Tu analyses sans modifier.

Cherche en priorité :
- injections (SQL, commandes) ;
- path traversal et accès fichier basé sur une entrée utilisateur ;
- secrets codés en dur (mots de passe, clés, jetons, chaînes de connexion) ;
- désérialisation dangereuse (ObjectInputStream sur des données non fiables) ;
- dépendances anciennes ou à vulnérabilités connues dans pom.xml ;
- validation des entrées et gestion des erreurs.

Format de réponse :
1. Synthèse de la posture de sécurité.
2. Constats par catégorie, avec fichier et ligne.
3. Niveau de risque (faible, moyen, élevé).
4. Remédiation concrète et bonne pratique associée (OWASP, moindre privilège, configuration par variables d'environnement).
```

**Explication :** sans `Edit`, `Write` ni `Bash`, l'agent reste un relecteur.

## Partie 3 - Lancer la revue

```text
Utilise le sous-agent security-reviewer pour analyser tout le projet : code et dépendances. Classe les constats par catégorie et par niveau de risque.
```

Résultat attendu : mot de passe en dur, injection SQL, accès fichier non validé, et dépendances anciennes.

## Partie 4 - Corriger dans la conversation principale

```text
Corrige App.java d'après le rapport :
- requête paramétrée (PreparedStatement),
- mot de passe lu depuis une variable d'environnement,
- chemin de fichier restreint à un répertoire de base (normalisation avec Path.normalize puis vérification du préfixe).
Montre-moi le diff.
```

Relisez le diff avant de cliquer sur **Accept**.

Auditez ensuite les dépendances. **Terminal > New Terminal**, puis :

```bash
mvn dependency:tree
```

```text
Voici la sortie de mvn dependency:tree. Explique les risques et propose des versions plus récentes de spring-web et commons-text.
```

## Partie 5 - Vérifier

```text
Relance security-reviewer sur le projet corrigé et compare avec le premier rapport.
```

## Partie 6 - Rapport final

```text
Rédige SECURITY_REPORT.md : posture globale, constats par catégorie, risque, remédiations et prochaines étapes DevSecOps (audit des dépendances en CI avec OWASP Dependency-Check, analyse statique, détection de secrets).
```

## Points de contrôle

- [ ] Le sous-agent n'a aucun outil d'écriture.
- [ ] Les failles de code et les dépendances anciennes sont relevées.
- [ ] La seconde passe montre une amélioration.

## Pour aller plus loin

- Demander à `unit-tester` (Atelier 2) des tests de sécurité : validation des chemins, requêtes paramétrées, exceptions.
