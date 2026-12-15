# Atelier 3 - Créer un sous-agent « Security Review »

## Objectifs

- Créer un sous-agent d'analyse de sécurité **en lecture seule**.
- Détecter secrets codés en dur, injection SQL, accès fichier non maîtrisé et dépendances obsolètes.
- Appliquer des corrections guidées et produire un rapport.

## Concept clé : la restriction d'outils

Un sous-agent limité à `Read, Grep, Glob` **ne peut pas modifier** le projet : cette limite est appliquée par Claude Code, pas simplement demandée dans le prompt. C'est la bonne approche pour un relecteur : il constate, il ne corrige pas.

## Prérequis

Atelier 0, Maven, JDK 17+. Notions d'OWASP Top 10.

## Partie 1 - Projet volontairement vulnérable (usage pédagogique uniquement)

```bash
mkdir security-review-lab && cd security-review-lab
git init
mvn archetype:generate -DgroupId=com.example -DartifactId=insecure-app \
  -DarchetypeArtifactId=maven-archetype-quickstart -DarchetypeVersion=1.5 -DinteractiveMode=false
cd insecure-app && code .
```

Demandez à Claude de préparer le terrain :

```text
Dans pom.xml, ajoute spring-web 5.2.0.RELEASE et commons-text 1.9 (volontairement anciens, pour un exercice de revue).
Remplace App.java par une classe de démonstration qui contient volontairement :
- un mot de passe de base de données codé en dur,
- une requête SQL construite par concaténation avec l'argument de la ligne de commande,
- une lecture de fichier à partir d'un chemin fourni par l'utilisateur sans validation.
Ajoute un commentaire en tête : « Code volontairement vulnérable - exercice uniquement ».
```

Faites un commit : `git add . && git commit -m "Application vulnérable de démonstration"`.

## Partie 2 - Créer le sous-agent

Créez `.claude/agents/security-reviewer.md` :

```markdown
---
name: security-reviewer
description: Ingénieur AppSec. À utiliser pour relire du code Java et ses dépendances et signaler vulnérabilités, secrets et mauvaises pratiques, avec niveau de risque et remédiation.
tools: Read, Grep, Glob
---
Tu es un ingénieur sécurité applicative intégré à l'équipe Java. Tu analyses sans modifier.

Cherche en priorité :
- injections (SQL, commandes), XSS, CSRF, exécution de code à distance ;
- path traversal et accès fichier basé sur une entrée utilisateur ;
- secrets codés en dur (mots de passe, clés, jetons, chaînes de connexion) ;
- dépendances anciennes ou à vulnérabilités connues dans pom.xml ;
- validation des entrées et encodage des sorties.

Format de réponse :
1. Synthèse de la posture de sécurité.
2. Constats par catégorie, avec fichier et ligne.
3. Niveau de risque (faible, moyen, élevé).
4. Remédiation concrète et bonne pratique associée (OWASP, moindre privilège, configuration par variables d'environnement).
```

**Explication :** l'absence de `Edit`, `Write` et `Bash` garantit que l'agent reste un relecteur.

## Partie 3 - Lancer la revue

```text
Utilise le sous-agent security-reviewer pour analyser tout le projet : code et pom.xml.
Classe les constats par catégorie et par niveau de risque.
```

Résultat attendu : le mot de passe codé en dur, l'injection SQL, l'accès fichier non validé et les dépendances anciennes sont identifiés.

## Partie 4 - Corriger avec Claude (conversation principale)

Le sous-agent a signalé, la conversation principale corrige :

```text
Corrige App.java d'après le rapport :
- requête paramétrée (PreparedStatement),
- mot de passe lu depuis une variable d'environnement,
- chemin de fichier restreint à un répertoire de base (normalisation et vérification).
Montre-moi le diff.
```

Relisez le diff avant d'accepter.

```text
Propose des versions plus récentes pour spring-web et commons-text et explique pourquoi elles sont préférables.
Puis lance mvn dependency:tree et résume les risques de dépendances.
```

## Partie 5 - Vérifier la correction

```text
Relance security-reviewer sur le projet corrigé et compare avec le premier rapport.
```

## Partie 6 - Rapport final

```text
Produis un rapport de revue de sécurité : posture globale, constats par catégorie, risque, remédiations et prochaines étapes DevSecOps
(scan de dépendances en CI, analyse statique). Enregistre-le dans SECURITY_REPORT.md.
```

## Points de contrôle

- [ ] Le sous-agent ne dispose d'aucun outil d'écriture.
- [ ] Les trois failles de code et les dépendances anciennes sont relevées.
- [ ] La seconde passe montre une amélioration.

## Pour aller plus loin

- Demander à `unit-tester` (Atelier 2) des tests de sécurité : validation des entrées, chemins d'exception.
