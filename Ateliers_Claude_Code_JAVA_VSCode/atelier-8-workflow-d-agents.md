# Atelier 8 - Réaliser un workflow d'agents

## Objectifs

- Concevoir une chaîne d'agents spécialisés qui collaborent : spécification, implémentation, test, revue de sécurité, revue finale.
- Orchestrer ces agents depuis une **commande slash personnalisée**.
- Automatiser des contrôles avec des **hooks**.

## Concepts

- **Workflow d'agents** : chaque agent a un rôle, des outils limités et un livrable. L'enchaînement est piloté par la conversation principale (l'orchestrateur).
- **Sous-agents** : fichiers dans `.claude/agents/` (voir Ateliers 2 et 3). Chacun travaille dans son propre contexte et renvoie un résumé.
- **Commande slash personnalisée** : un fichier Markdown dans `.claude/commands/` devient une commande `/nom`. `$ARGUMENTS` y représente le texte saisi après la commande.
- **Hooks** : commandes exécutées automatiquement à des moments précis (par exemple après une modification de fichier), configurées dans `.claude/settings.json`.

## Scénario

Ajouter une fonctionnalité « frais de retard » à l'application bibliothèque de l'Atelier 1 : une amende de 0,50 par jour de retard, plafonnée à 20.

Schéma du workflow :

```text
/feature <description>
   |
   v
spec-writer  ->  implementer  ->  unit-tester  ->  security-reviewer  ->  reviewer
 (spécification)   (code)          (tests)           (sécurité)           (conformité)
```

## Partie 1 - Préparer le projet

Reprenez le projet `library-management` de l'Atelier 1 (ou recréez-le), avec `CLAUDE.md` et `unit-tester` (Atelier 2) et `security-reviewer` (Atelier 3) copiés dans `.claude/agents/`.

## Partie 2 - Créer les agents manquants

`.claude/agents/spec-writer.md` :

```markdown
---
name: spec-writer
description: Transforme une demande fonctionnelle en spécification courte et testable. À utiliser en premier pour toute nouvelle fonctionnalité.
tools: Read, Grep, Glob, Write
---
Tu rédiges une spécification dans docs/specs/<nom>.md avec : objectif, règles métier, cas limites,
critères d'acceptation numérotés, classes concernées. Tu ne modifies aucun code.
```

`.claude/agents/implementer.md` :

```markdown
---
name: implementer
description: Implémente une fonctionnalité Java à partir d'une spécification existante dans docs/specs. À utiliser après spec-writer.
tools: Read, Grep, Glob, Edit, Write, Bash
---
Tu lis la spécification indiquée, tu implémentes uniquement ce qu'elle demande en suivant CLAUDE.md,
tu compiles avec mvn -q compile et tu résumes les fichiers modifiés. Tu n'écris pas de tests.
```

`.claude/agents/reviewer.md` :

```markdown
---
name: reviewer
description: Relecteur final. Compare les fichiers modifiés à la spécification et signale les écarts. À utiliser avant de conclure une fonctionnalité.
tools: Read, Grep, Glob
---
Tu relis du code que tu n'as pas écrit. Vérifie que chaque critère d'acceptation est implémenté et testé.
Signale uniquement les écarts qui touchent la correction. Ignore le style.
```

**Explication :** `spec-writer` peut écrire mais pas lancer de commandes ; `reviewer` est en lecture seule ; `implementer` code mais ne teste pas : la séparation des rôles évite qu'un agent valide son propre travail.

Vérifiez avec `/agents` que les cinq agents sont listés.

## Partie 3 - Créer la commande d'orchestration

`.claude/commands/feature.md` :

```markdown
---
description: Workflow complet spécification, implémentation, tests, sécurité, revue
---
Réalise la fonctionnalité suivante : $ARGUMENTS

Déroule ces étapes dans l'ordre, en utilisant le sous-agent indiqué à chaque étape :
1. spec-writer : écrire la spécification dans docs/specs.
2. Montre-moi la spécification et attends ma validation avant de continuer.
3. implementer : implémenter la spécification.
4. unit-tester : générer les tests de la fonctionnalité et exécuter mvn test.
5. security-reviewer : relire les fichiers modifiés.
6. reviewer : comparer le code à la spécification.
7. Termine par une synthèse : fichiers modifiés, résultat des tests, risques restants, points à décider.
Si une étape échoue, corrige ou demande-moi une décision avant de poursuivre.
```

**Explication :** l'étape 2 est un **point de validation humaine** : l'orchestrateur s'arrête et attend votre accord. C'est un principe de conception des workflows d'agents.

## Partie 4 - Exécuter le workflow

Tapez dans le panneau Claude Code :

```text
/feature Ajouter des frais de retard : 0,50 par jour de retard, plafonnés à 20, calculés au retour d'un livre emprunté
```

À chaque étape, observez :
- quel sous-agent est appelé ;
- les outils qu'il utilise ;
- le résumé renvoyé à la conversation principale.

Validez la spécification, ou corrigez-la : par exemple « le plafond est de 15 ».

## Partie 5 - Ajouter un hook de contrôle automatique

Créez ou complétez `.claude/settings.json` pour compiler après chaque modification de fichier :

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "mvn -q -DskipTests compile" }
        ]
      }
    ]
  }
}
```

**Explication :** un hook s'exécute automatiquement, sans que Claude ait à y penser. Ici, toute erreur de compilation est détectée dès la modification. Le champ `matcher` désigne les outils concernés (`Edit` et `Write`).

Relancez `/feature` sur une petite évolution (par exemple une remise pour les membres) et observez le déclenchement du hook.

## Partie 6 - Évaluer et améliorer le workflow

Posez-vous les questions :
- Quel agent a produit le résultat le plus utile ? Le moins utile ?
- Les descriptions des agents sont-elles assez précises pour une délégation correcte ?
- Faut-il un point de validation humaine supplémentaire (par exemple avant l'implémentation) ?
- Quels outils faut-il retirer à chaque agent ?

Améliorez ensuite un agent :

```text
Relis .claude/agents/reviewer.md et propose une version plus précise : format de rapport,
critères de gravité, et liste des fichiers vérifiés.
```

## Partie 7 - Partager le workflow

Versionnez `.claude/agents/`, `.claude/commands/` et `.claude/settings.json` dans Git : toute l'équipe retrouve le même workflow.

```bash
git add .claude docs CLAUDE.md
git commit -m "Workflow d'agents : spécification, implémentation, tests, sécurité, revue"
```

## Points de contrôle

- [ ] Cinq sous-agents visibles dans `/agents`.
- [ ] `/feature` enchaîne les étapes et s'arrête pour validation de la spécification.
- [ ] Chaque agent respecte la liste d'outils définie.
- [ ] Le hook se déclenche après une modification de fichier.

## Pour aller plus loin

- Ajouter un agent `doc-writer` qui met à jour README et Javadoc.
- Lancer plusieurs agents de revue indépendants en parallèle et comparer leurs rapports.
- Connecter le serveur MCP de l'Atelier 7 pour que le workflow crée automatiquement une tâche de suivi.
