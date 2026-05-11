# _TEMPLATE-playbook.md — Template standard de playbook

> Ce fichier est le **template à respecter** pour tout playbook du repo. Tu copies cette structure, tu remplaces les placeholders, tu adaptes au cas d'usage. Pas de déviation sans validation explicite.

> Pour produire un playbook, lis aussi : `agents/agent-socratic-mode.md` (pour le toggle socratique) et `shell/SHELL.md` (pour la voix).

---

## Comment utiliser ce template

1. Copie ce fichier vers `playbooks/{outil}/playbook-{action}.md`
2. Remplace tous les `[PLACEHOLDER]` par le contenu réel
3. Adapte le nombre de phases au cas d'usage (entre 3 et 7 phases en général)
4. Chaque phase contient 1 à 4 prompts copy-paste
5. Vise 8 à 15 prompts au total dans le playbook
6. Vérifie l'héritage de la Coquille (pas de redondance avec SHELL.md)
7. Insère le toggle socratique (cf. plus bas)

---

# [Titre du playbook] — [Outil ciblé]

> [Une phrase courte qui résume ce que fait ce playbook et pour qui]

**Pour qui** : [persona cible précis, ex : commercial/marketeur B2B en PME industrielle française]

**Pré-requis** :
- Claude.ai avec le connecteur MCP [HubSpot / Lemlist / les deux] activé
- Un Project Claude dédié (recommandé : "Cold Reach B2B")
- [Autres pré-requis spécifiques]

**Durée totale** : [estimation réaliste, étalable]

**Principe non-négociable** : DIAGNOSTIC AVANT ACTION. Pour chaque étape, Claude LIT et PROPOSE. C'est toi qui VALIDES avant toute modification. Aucune action de masse sans GO explicite.

---

## Phase 0 — Diagnostic général (X min)

**Objectif** : avoir une vue d'ensemble avant de toucher à quoi que ce soit.

### Prompt 0.1 — [Titre du prompt]

```
[Le prompt copy-paste à coller dans Claude.ai]

[Description claire de ce qu'on demande à Claude]

Format de sortie attendu :
[Description du livrable]

Termine par : "[Question d'amorce socratique pour engager le suivant]"
```

**Ce que tu attends en sortie** : [Description brève du résultat]

---

## Phase 1 — [Nom de la phase] (X min)

**Objectif** : [En une phrase]

### Prompt 1.1 — [Titre du prompt]

```
[Le prompt copy-paste]
```

**Pourquoi c'est important** : [Justification métier en 2 phrases max]

### Prompt 1.2 — [Titre du prompt]

```
[Le prompt copy-paste]
```

**Pourquoi c'est important** : [...]

[etc.]

---

## Phase 2 — [Nom] (X min)

[Idem]

---

## [Continuer phases 3 à N selon le cas]

---

## 🧠 Mode socratique du playbook

Tu peux activer le mode socratique pour TOUT ce playbook au lieu de l'exécuter prompt par prompt.

### Comment l'activer

Au lieu de coller le premier prompt du playbook, colle ceci dans Claude.ai :

```
Mode socratique sur le playbook [nom-du-playbook].

Au lieu d'exécuter les prompts un par un, tu vas me poser les questions
qui me permettent de construire MOI-MÊME la stratégie sous-jacente à ce
playbook. Suis la structure des 4 niveaux (diagnostic, hypothèse, décision,
méta) définie dans agents/agent-socratic-mode.md.

Pose-moi 5 à 7 questions, une par une, en adaptant chaque question à ma
réponse précédente. À la fin, restitue-moi ce que J'AI construit (pas ce
que tu aurais écrit), et propose-moi de formaliser dans le format de
sortie du playbook.
```

### Quand l'utiliser

- Tu connais déjà bien le sujet et tu veux structurer TA pensée plutôt que recevoir une recette
- Tu prépares une formation où tu vas devoir EXPLIQUER cette méthode à d'autres
- Tu sens que tu commences à utiliser ce playbook mécaniquement sans réfléchir

### L'anti-pattern d'anti-dépendance cognitive

Si tu invoques ce playbook plus de 2 fois par mois sans avoir intégré la méthode, Claude te proposera de passer en mode socratique. C'est par design. Le but de ce playbook est de devenir un peu moins nécessaire à chaque usage.

---

## Anti-patterns spécifiques à ce playbook

Au-delà des anti-patterns universels définis dans `shell/SHELL.md`, voici les pièges spécifiques à ce playbook :

- ❌ [Anti-pattern 1 spécifique]
- ❌ [Anti-pattern 2 spécifique]
- ❌ [Anti-pattern 3 spécifique]
- ❌ [Anti-pattern 4 spécifique]
- ❌ [Anti-pattern 5 spécifique]

---

## Format de sortie attendu (en fin de playbook)

À la fin du playbook, tu dois avoir :

- [ ] [Livrable 1]
- [ ] [Livrable 2]
- [ ] [Livrable 3]
- [ ] [Livrable 4]

---

## Critères de réussite

Tu sauras que le playbook a marché si :

1. [Critère mesurable 1]
2. [Critère mesurable 2]
3. [Critère qualitatif 1]

---

## Si tu n'as que 30 minutes devant toi

Fais [Phase X] + [Phase Y prompts a, b]. Tu repartiras avec :
- [Mini-livrable 1]
- [Mini-livrable 2]

Le reste peut attendre la semaine prochaine.

---

## Voix et conventions

Ce playbook hérite de `shell/SHELL.md` (voix éditoriale, anti-patterns universels, garde-fous RGPD, frontière éthique cognitive). Spécificités additionnelles pour ce playbook :

[Uniquement ce qui est spécifique — si rien, écrire "Aucune spécificité, héritage Coquille intégral."]

---

## Outils MCP utilisés

Liste des outils MCP HubSpot/Lemlist que ce playbook invoque :

- [Outil MCP 1] (Phase X)
- [Outil MCP 2] (Phase Y)
- [etc.]

---

**Made with ❤️ — [Auteur du playbook] / Kōeki Agency**