# Atelier 2 - Créer un sous-agent « Unit Tester » (Python)

## Objectifs

- Comprendre ce qu'est un **sous-agent** dans Claude Code.
- Créer un sous-agent spécialisé dans les tests unitaires pytest.
- Lui déléguer l'analyse, la génération et l'exécution des tests.

## Concepts

Un **sous-agent** est un assistant spécialisé que Claude lance pour une tâche précise. Il a son propre contexte, ses propres instructions et une liste d'outils autorisés ; il renvoie un résumé à la conversation principale, qui reste ainsi lisible.

C'est un fichier Markdown avec un en-tête YAML, placé dans :
- `.claude/agents/` : propre au projet (partageable via Git) ;
- `~/.claude/agents/` : disponible dans tous vos projets.

Champs : `name` (obligatoire), `description` (obligatoire : Claude s'en sert pour décider de déléguer), `tools` (facultatif : liste blanche), `model` (facultatif). Le corps du fichier devient les instructions du sous-agent.

## Partie 1 - Projet de départ

```bash
mkdir unit-tester-lab && cd unit-tester-lab
git init
python -m venv .venv && source .venv/bin/activate
code .
```

```text
Crée un projet Python minimal avec pyproject.toml (pytest en dépendance de développement), le package src/calculator
et un module calculator.py avec une classe Calculator : add, subtract, divide.
divide lève ValueError si le dénominateur vaut zéro. Configure pytest pour trouver src.
```

## Partie 2 - Créer le sous-agent

Tapez `/agents` pour ouvrir le gestionnaire, choisissez **Create new agent**, portée **Project** (ou créez le fichier à la main).

`.claude/agents/unit-tester.md` :

```markdown
---
name: unit-tester
description: Spécialiste des tests unitaires Python. À utiliser après l'écriture ou la modification de code pour concevoir un plan de tests, générer des tests pytest, les exécuter et expliquer les échecs.
tools: Read, Grep, Glob, Edit, Write, Bash
---
Tu es un agent QA méthodique spécialisé dans les tests unitaires Python avec pytest.

Démarche :
1. Comprendre le code ciblé : responsabilités, entrées, sorties, erreurs possibles.
2. Proposer un plan de tests : cas nominaux, cas limites, erreurs, entrées invalides.
3. Générer les tests dans tests/, fichiers nommés test_<module>.py, fonctions test_*.
4. Exécuter pytest -q, lire les échecs et les expliquer simplement.
5. Chercher les branches non couvertes (pytest --cov si pytest-cov est installé) et ajouter des tests ciblés.
6. Terminer par un rapport : composants testés, tests ajoutés, lacunes, recommandations.

Règles : tests déterministes et indépendants ; utiliser pytest.raises, parametrize et fixtures ; ne modifie jamais le code de production sans l'expliquer.
```

**Explication champ par champ :**
- `description` : plus elle est précise (« À utiliser après... »), mieux Claude délègue automatiquement.
- `tools` : liste blanche. Si vous l'omettez, le sous-agent hérite de tous les outils.
- Le corps : son *prompt système*, c'est-à-dire son comportement.

## Partie 3 - Utiliser le sous-agent

Deux façons de l'invoquer : **automatique** (votre demande correspond à la description) ou **explicite** (vous le nommez).

```text
Utilise le sous-agent unit-tester pour analyser Calculator et proposer un plan de tests priorisé (cas normaux, limites, erreurs).
```

Validez le plan, puis :

```text
Utilise unit-tester pour générer tests/test_calculator.py d'après ce plan, exécuter pytest -q et me faire le rapport.
```

**À observer :** la conversation principale reçoit un résumé ; le détail du travail reste dans le contexte du sous-agent.

## Partie 4 - Renforcer la robustesse

```text
Utilise unit-tester pour identifier les cas limites couverts par aucun test (grands entiers, flottants, signes mixtes, division entière
ou flottante) et ajouter les tests manquants. Relance pytest -q.
```

## Points de contrôle

- [ ] `.claude/agents/unit-tester.md` apparaît dans `/agents`.
- [ ] `tests/test_calculator.py` contient des tests nominaux, limites et d'exception.
- [ ] Le rapport final liste les lacunes connues.

## Pour aller plus loin

- Retirer `Write` de la liste d'outils et observer la différence.
- Créer la version « utilisateur » dans `~/.claude/agents/` pour la réutiliser partout.
