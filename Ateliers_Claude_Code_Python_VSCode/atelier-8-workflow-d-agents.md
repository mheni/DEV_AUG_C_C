# Atelier 8 - Réaliser un workflow d'agents (Python)

## Objectifs

- Concevoir une chaîne d'agents spécialisés : spécification, implémentation, tests, revue de sécurité, revue finale.
- Orchestrer ces agents depuis une **commande slash personnalisée**.
- Automatiser des contrôles avec des **hooks**.

## Concepts

- **Workflow d'agents** : chaque agent a un rôle, des outils limités et un livrable ; la conversation principale joue le rôle d'orchestrateur.
- **Sous-agents** : fichiers de `.claude/agents/` (Ateliers 2 et 3), chacun avec son propre contexte.
- **Commande slash personnalisée** : un fichier Markdown de `.claude/commands/` devient une commande `/nom` ; `$ARGUMENTS` représente le texte saisi après la commande.
- **Hooks** : commandes exécutées automatiquement à des moments précis, configurées dans `.claude/settings.json`.

## Scénario

Ajouter une fonctionnalité « frais de retard » à l'application bibliothèque de l'Atelier 1 : 0,50 par jour de retard, plafonné à 20.

```text
/feature <description>
   |
   v
spec-writer -> implementer -> unit-tester -> security-reviewer -> reviewer
 (spécification)   (code)       (tests)         (sécurité)       (conformité)
```

## Partie 1 - Préparer le projet

1. Ouvrez le dossier `library-management` de l'Atelier 1 : **File > Open Folder**.
2. Cliquez sur **Terminal > New Terminal** et créez les dossiers :

```bash
mkdir -p .claude/agents .claude/commands docs/specs
```

3. Copiez-y `unit-tester.md` (Atelier 2) et `security-reviewer.md` (Atelier 3) dans `.claude/agents/`.

## Partie 2 - Créer les agents manquants

Dans l'explorateur VS Code, créez les trois fichiers suivants dans `.claude/agents/`.

`spec-writer.md` :

```markdown
---
name: spec-writer
description: Transforme une demande fonctionnelle en spécification courte et testable. À utiliser en premier pour toute nouvelle fonctionnalité.
tools: Read, Grep, Glob, Write
---
Tu rédiges une spécification dans docs/specs/<nom>.md : objectif, règles métier, cas limites,
critères d'acceptation numérotés, modules concernés. Tu ne modifies aucun code.
```

`implementer.md` :

```markdown
---
name: implementer
description: Implémente une fonctionnalité Python à partir d'une spécification existante dans docs/specs. À utiliser après spec-writer.
tools: Read, Grep, Glob, Edit, Write, Bash
---
Tu lis la spécification indiquée, tu implémentes uniquement ce qu'elle demande en suivant CLAUDE.md (annotations de type, docstrings, PEP 8),
tu vérifies la syntaxe avec python -m compileall -q src et tu résumes les fichiers modifiés. Tu n'écris pas de tests.
```

`reviewer.md` :

```markdown
---
name: reviewer
description: Relecteur final. Compare les fichiers modifiés à la spécification et signale les écarts. À utiliser avant de conclure une fonctionnalité.
tools: Read, Grep, Glob
---
Tu relis du code que tu n'as pas écrit. Vérifie que chaque critère d'acceptation est implémenté et testé.
Signale uniquement les écarts qui touchent la correction. Ignore le style.
```

**Explication :** `spec-writer` écrit mais ne lance pas de commandes ; `reviewer` est en lecture seule ; `implementer` code mais ne teste pas. Cette séparation évite qu'un agent valide son propre travail.

Tapez `/agents` dans Claude Code : les cinq agents doivent être listés.

## Partie 3 - Commande d'orchestration

Créez `.claude/commands/feature.md` :

```markdown
---
description: Workflow complet spécification, implémentation, tests, sécurité, revue
---
Réalise la fonctionnalité suivante : $ARGUMENTS

Déroule ces étapes dans l'ordre, avec le sous-agent indiqué :
1. spec-writer : écrire la spécification dans docs/specs.
2. Montre-moi la spécification et attends ma validation avant de continuer.
3. implementer : implémenter la spécification.
4. unit-tester : écrire les tests de la fonctionnalité et exécuter pytest -q.
5. security-reviewer : relire les fichiers modifiés.
6. reviewer : comparer le code à la spécification.
7. Termine par une synthèse : fichiers modifiés, résultat des tests, risques restants, points à décider.
Si une étape échoue, corrige ou demande-moi une décision avant de poursuivre.
```

**Explication :** l'étape 2 est un **point de validation humaine** : l'orchestrateur s'arrête et attend votre accord.

## Partie 4 - Exécuter le workflow

Dans la zone de saisie de Claude Code, tapez :

```text
/feature Ajouter des frais de retard : 0,50 par jour de retard, plafonnés à 20, calculés au retour d'un livre emprunté
```

À chaque étape, observez quel sous-agent est appelé, quels outils il utilise et quel résumé revient dans la conversation principale. Validez ou corrigez la spécification (par exemple « le plafond est de 15 »).

## Partie 5 - Hook de contrôle automatique

Créez `.claude/settings.json` :

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "python -m compileall -q src" }
        ]
      }
    ]
  }
}
```

**Explication :** un hook s'exécute automatiquement, sans que Claude ait à y penser. Ici, toute erreur de syntaxe est détectée dès la modification. `matcher` désigne les outils concernés (`Edit` et `Write`).

Relancez `/feature` sur une petite évolution (par exemple une remise pour les membres) et observez le déclenchement du hook.

## Partie 6 - Évaluer et améliorer

- Quel agent a produit le résultat le plus utile ? Le moins utile ?
- Les descriptions sont-elles assez précises pour une délégation correcte ?
- Faut-il un point de validation humaine supplémentaire (par exemple avant l'implémentation) ?
- Quels outils faut-il retirer à chaque agent ?

```text
Relis .claude/agents/reviewer.md et propose une version plus précise : format de rapport, critères de gravité, liste des fichiers vérifiés.
```

## Partie 7 - Partager le workflow

**Terminal > New Terminal**, puis :

```bash
git add .claude docs CLAUDE.md
git commit -m "Workflow d'agents : spécification, implémentation, tests, sécurité, revue"
```

Toute l'équipe retrouve le même workflow en clonant le dépôt.

## Points de contrôle

- [ ] Cinq sous-agents visibles dans `/agents`.
- [ ] `/feature` enchaîne les étapes et s'arrête pour validation de la spécification.
- [ ] Chaque agent respecte sa liste d'outils.
- [ ] Le hook se déclenche après une modification de fichier.

## Pour aller plus loin

- Agent `doc-writer` qui met à jour README et docstrings.
- Plusieurs agents de revue indépendants en parallèle, comparaison de leurs rapports.
- Brancher le serveur MCP de l'Atelier 7 pour créer automatiquement une tâche de suivi.
