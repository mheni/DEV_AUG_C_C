# Atelier 3 - Créer un sous-agent « Security Review » (Python)

## Objectifs

- Créer un sous-agent d'analyse de sécurité **en lecture seule**.
- Détecter secrets codés en dur, injection SQL, accès fichier non maîtrisé, désérialisation dangereuse et dépendances obsolètes.
- Corriger de façon guidée et produire un rapport.

## Concept clé : la restriction d'outils

Un sous-agent limité à `Read, Grep, Glob` **ne peut pas modifier** le projet : la limite est appliquée par Claude Code, pas seulement demandée dans le prompt. C'est le bon réglage pour un relecteur : il constate, il ne corrige pas.

## Partie 1 - Projet volontairement vulnérable (usage pédagogique uniquement)

```bash
mkdir security-review-lab && cd security-review-lab
git init
python -m venv .venv && source .venv/bin/activate
code .
```

```text
Crée un petit projet Python de démonstration, volontairement vulnérable, pour un exercice de revue :
- app.py avec : un mot de passe codé en dur, une requête SQL sqlite3 construite par concaténation avec un argument de ligne de commande,
  une lecture de fichier à partir d'un chemin fourni par l'utilisateur sans validation, et un yaml.load sans Loader sûr ;
- requirements.txt avec d'anciennes versions de requests et PyYAML.
Ajoute en tête de app.py un commentaire : « Code volontairement vulnérable - exercice uniquement ».
```

Committez : `git add . && git commit -m "Application vulnérable de démonstration"`.

## Partie 2 - Créer le sous-agent

`.claude/agents/security-reviewer.md` :

```markdown
---
name: security-reviewer
description: Ingénieur AppSec. À utiliser pour relire du code Python et ses dépendances et signaler vulnérabilités, secrets et mauvaises pratiques, avec niveau de risque et remédiation.
tools: Read, Grep, Glob
---
Tu es un ingénieur sécurité applicative intégré à l'équipe Python. Tu analyses sans modifier.

Cherche en priorité :
- injections (SQL, commandes shell, subprocess avec shell=True), eval/exec ;
- path traversal et accès fichier basé sur une entrée utilisateur ;
- secrets codés en dur (mots de passe, clés, jetons, chaînes de connexion) ;
- désérialisation dangereuse (pickle, yaml.load sans SafeLoader) ;
- dépendances anciennes ou à vulnérabilités connues dans requirements.txt ou pyproject.toml ;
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
Utilise le sous-agent security-reviewer pour analyser tout le projet : code et dépendances.
Classe les constats par catégorie et par niveau de risque.
```

Résultat attendu : mot de passe codé en dur, injection SQL, accès fichier non validé, `yaml.load` dangereux et dépendances anciennes.

## Partie 4 - Corriger dans la conversation principale

```text
Corrige app.py d'après le rapport :
- requête paramétrée avec sqlite3 (placeholders ?),
- mot de passe lu depuis une variable d'environnement,
- chemin de fichier restreint à un répertoire de base (pathlib : resolve puis vérification du parent),
- yaml.safe_load.
Montre-moi le diff.
```

Relisez le diff avant d'accepter.

```text
Propose des versions plus récentes de requests et PyYAML et explique pourquoi elles sont préférables.
Explique-moi comment auditer les dépendances avec l'outil pip-audit, puis lance-le si je l'approuve.
```

## Partie 5 - Vérifier

```text
Relance security-reviewer sur le projet corrigé et compare avec le premier rapport.
```

## Partie 6 - Rapport final

```text
Produis SECURITY_REPORT.md : posture globale, constats par catégorie, risque, remédiations et prochaines étapes DevSecOps
(pip-audit en CI, analyse statique avec bandit, détection de secrets).
```

## Points de contrôle

- [ ] Le sous-agent n'a aucun outil d'écriture.
- [ ] Les failles de code et les dépendances anciennes sont relevées.
- [ ] La seconde passe montre une amélioration.

## Pour aller plus loin

- Demander à `unit-tester` (Atelier 2) des tests de sécurité : validation des chemins, requêtes paramétrées, exceptions.
