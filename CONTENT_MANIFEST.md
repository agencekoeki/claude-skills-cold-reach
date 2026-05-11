# CONTENT_MANIFEST.md — Roadmap de contenu du repo (v2)

> Liste structurée de tout ce qui doit aller dans le repo. Sert de feuille de route pour Claude Code à chaque session. Tu lis ce fichier au démarrage, tu vois où on en est, tu proposes par où on continue.
>
> **Version 2** : repositionnement explicite autour de HubSpot et Lemlist comme cœur opérationnel. Passage de 4 playbooks à 14 playbooks structurés. Objectif quantitatif : ~150 prompts orchestrés HubSpot/Lemlist au total.

---

## Légende des statuts

- ✅ **DONE** : produit, testé, mergé sur `main`
- 🚧 **WIP** : production en cours dans une branche
- 📝 **TO PRODUCE** : à produire, contenu disponible (transcripts antérieurs, skills déjà rédigées hors repo)
- 💡 **TO DESIGN** : à concevoir from scratch
- ⏸️ **PAUSED** : production démarrée puis suspendue

---

## Couche 0 — Fondations du repo

| Fichier | Statut | Source | Note |
|---|---|---|---|
| `README.md` | ✅ DONE | Conv. amorce v2 | Vitrine SEO repositionnée HubSpot+Lemlist |
| `CLAUDE.md` | ✅ DONE | Conv. amorce v2 | Brief permanent avec section "Cœur opérationnel HubSpot+Lemlist" |
| `ARCHITECTURE.md` | ✅ DONE | Conv. amorce | Doc 4 couches + Coquille/Hub + maïeutique |
| `shell/SHELL.md` | ✅ DONE | Conv. amorce | La Coquille v1.0 |
| `agents/agent-skill-writer.md` | ✅ DONE | Conv. amorce | Sous-agent écriture |
| `agents/agent-skill-reviewer.md` | ✅ DONE | Conv. amorce | Sous-agent revue |
| `agents/agent-skill-tester.md` | ✅ DONE | Conv. amorce | Sous-agent test/eval |
| `agents/agent-socratic-mode.md` | ✅ DONE | Conv. amorce | Sous-agent maïeutique |
| `evals/EVAL_FRAMEWORK.md` | ✅ DONE | Conv. amorce | Méthode d'évaluation |
| `CONTRIBUTING.md` | ✅ DONE | Conv. amorce | Guide de contribution |
| `playbooks/_TEMPLATE-playbook.md` | ✅ DONE | Conv. amorce v2 | Template standard de playbook |
| `LICENSE` | ✅ DONE | Phase 1 | MIT — Kōeki Agency / Sébastien Grillot |
| `CHANGELOG.md` | ✅ DONE | Phase 1 | Keep a Changelog FR, prêt pour v0.1.0 |
| `.gitignore` | ✅ DONE | Phase 1 | Standards Win/macOS/Linux + spécificités repo |

**Phase 1 — Close. Prochaine étape : Phase 2 (skills phare + méta-prompts).**

---

## Couche 1 — Skills d'expertise B2B générique

Ces 7 skills ont été rédigées en amont, en dehors du repo. Elles doivent être reprises, adaptées à la Coquille, enrichies du mode socratique, et testées.

### Skills à reprendre depuis conversations antérieures

| Skill | Statut | Source du contenu | Action requise |
|---|---|---|---|
| `skills/b2b-personas-jtbd/SKILL.md` | 📝 TO PRODUCE | `01_b2b-personas-jtbd.md` | Reprendre + Coquille + socratique + tests |
| `skills/b2b-lead-magnet/SKILL.md` | 📝 TO PRODUCE | `02_lead-magnet-b2b.md` | Idem |
| `skills/b2b-cold-copy-psy/SKILL.md` | 📝 TO PRODUCE | `03_cold-copy-psy.md` | Idem |
| `skills/b2b-reply-handling/SKILL.md` | 📝 TO PRODUCE | `07_b2b-reply-handling.md` | Idem |
| `skills/hubspot-pipeline-b2b/SKILL.md` | 📝 TO PRODUCE | `04_hubspot-pipeline-b2b.md` | Idem |
| `skills/lemlist-deliverability/SKILL.md` | 📝 TO PRODUCE | `05_lemlist-deliverability.md` | Idem |
| `skills/lemlist-audit-campagne/SKILL.md` | 📝 TO PRODUCE | `06_lemlist-audit-campagne.md` | Idem |

### Process pour chaque skill

1. Sébastien colle le contenu source
2. CC produit la v1 du SKILL.md (agent-skill-writer)
3. CC génère les evals (agent-skill-tester)
4. Si besoin, audit (agent-skill-reviewer)
5. Commit en branche skill/{nom}

Estimation : ~4 prompts CC par skill × 7 skills = **28 prompts** pour cette couche.

### Skills socratiques pures (v1.2 — à concevoir)

Skills qui n'ont QUE le mode socratique. Reportées en v1.2.

---

## Couche 2 — Méta-prompts

| Méta-prompt | Statut | Source | Action |
|---|---|---|---|
| `meta-prompts/meta-prompt-hubspot-skill-creator.md` | 📝 TO PRODUCE | Conv. antérieure | Reprendre + appliquer Coquille |
| `meta-prompts/meta-prompt-lemlist-skill-creator.md` | 📝 TO PRODUCE | Conv. antérieure | Reprendre + appliquer Coquille |

Estimation : 2 prompts CC par méta-prompt × 2 = **4 prompts**.

---

## Couche 3 — Playbooks d'orchestration HubSpot et Lemlist

**C'est la couche centrale du repo. C'est ici que vivent les ~150 prompts opérationnels.**

Chaque playbook contient 8 à 15 prompts copy-paste pour Claude.ai (avec MCP HubSpot et/ou Lemlist activés), organisés en phases consommables.

### 🎯 Playbooks HubSpot (8 au total)

| Playbook | Statut | Prompts est. | Description |
|---|---|---|---|
| `playbooks/hubspot/playbook-setup-crm-outreach.md` | 📝 TO PRODUCE | 15 | Set-up complet HubSpot avant 1ère campagne outbound (déjà produit en source) |
| `playbooks/hubspot/playbook-launch-first-campaign.md` | 💡 TO DESIGN | 12 | Lancement 1ère campagne outbound depuis HubSpot |
| `playbooks/hubspot/playbook-weekly-pipeline-review.md` | 💡 TO DESIGN | 8 | Revue hebdo de pipeline en 5 minutes |
| `playbooks/hubspot/playbook-deal-pipeline-design.md` | 💡 TO DESIGN | 12 | Design d'un pipeline de deals B2B from scratch |
| `playbooks/hubspot/playbook-list-segmentation-icp.md` | 💡 TO DESIGN | 10 | Segmentation par ICP — création de smart lists |
| `playbooks/hubspot/playbook-reporting-monthly.md` | 💡 TO DESIGN | 10 | Reporting mensuel commercial structuré |
| `playbooks/hubspot/playbook-data-quality-fix.md` | 💡 TO DESIGN | 12 | Hygiène de données avancée (post set-up) |
| `playbooks/hubspot/playbook-buying-committee-tracking.md` | 💡 TO DESIGN | 10 | Tracking buying committee multi-décideurs |

**Total HubSpot : 8 playbooks × ~11 prompts = ~89 prompts orchestrés**

### 🎯 Playbooks Lemlist (6 au total)

| Playbook | Statut | Prompts est. | Description |
|---|---|---|---|
| `playbooks/lemlist/playbook-setup-lemlist-outreach.md` | 💡 TO DESIGN | 15 | Set-up complet Lemlist avant 1ère campagne |
| `playbooks/lemlist/playbook-launch-first-campaign.md` | 💡 TO DESIGN | 12 | Lancement d'une campagne (de l'ICP à l'envoi) |
| `playbooks/lemlist/playbook-audit-campaign-deep.md` | 💡 TO DESIGN | 10 | Audit profond d'une campagne sous-performante |
| `playbooks/lemlist/playbook-deliverability-rescue.md` | 💡 TO DESIGN | 10 | Remontée d'un domaine sender en difficulté |
| `playbooks/lemlist/playbook-ab-testing-systematic.md` | 💡 TO DESIGN | 10 | A/B testing systématique |
| `playbooks/lemlist/playbook-lookalike-from-customers.md` | 💡 TO DESIGN | 8 | Génération leads lookalike depuis closed-won HubSpot |

**Total Lemlist : 6 playbooks × ~11 prompts = ~65 prompts orchestrés**

### 🎯 TOTAUX Couche 3

- **14 playbooks** (8 HubSpot + 6 Lemlist)
- **~154 prompts orchestrés** au total
- Estimation production : ~3 prompts CC par playbook × 14 = **42 prompts CC** pour cette couche

---

## Couche 4 — Références méthodologiques

| Référence | Statut | Description |
|---|---|---|
| `references/reference-jtbd-strategyn.md` | 💡 TO DESIGN | La méthode Ulwick JTBD complète |
| `references/reference-rgpd-b2b-france.md` | 💡 TO DESIGN | Détail RGPD français pour cold outbound |
| `references/reference-buying-committee-industrial.md` | 💡 TO DESIGN | Rôles types buying committee industriel B2B |
| `references/reference-cold-email-benchmarks-2026.md` | 💡 TO DESIGN | Benchmarks open/reply/bounce 2026 par secteur |
| `references/reference-frameworks-cold-copy.md` | 💡 TO DESIGN | PAS, BAB, AIDA, Signal-Based |

Estimation : ~2 prompts CC par référence × 5 = **10 prompts** pour cette couche.

---

## Récapitulatif effort total v1.0

| Couche | Quantité | Prompts CC estimés |
|---|---|---|
| Couche 0 (Fondations restantes) | 3 fichiers (LICENSE, CHANGELOG, gitignore) | 2 prompts |
| Couche 1 (Skills) | 7 skills | 28 prompts |
| Couche 2 (Méta-prompts) | 2 méta-prompts | 4 prompts |
| Couche 3 (Playbooks HubSpot) | 8 playbooks | 24 prompts |
| Couche 3 (Playbooks Lemlist) | 6 playbooks | 18 prompts |
| Couche 4 (Références) | 5 références | 10 prompts |
| **TOTAL v1.0** | | **~86 prompts CC** |

Cela représente environ **4 à 6 sessions de 2h** avec CC, étalées sur 2-3 semaines.

**Côté livrable utilisateur final :**
- 7 skills d'expertise B2B
- 2 méta-prompts de personnalisation
- 14 playbooks orchestrés HubSpot + Lemlist
- ~154 prompts copy-paste prêts à l'emploi
- 5 références méthodologiques

---

## Plan de release suggéré

### Phase 1 — Fondations closes (1 session, 2h)
- LICENSE + CHANGELOG + .gitignore
- Premier commit propre sur `main`
- Tag v0.1

### Phase 2 — Skills phare + méta-prompts (2 sessions de 2h)
- Couche 1 : 3 skills phare (cold-copy-psy, hubspot-pipeline, lemlist-deliverability)
- Couche 2 : 2 méta-prompts
- Tag v0.2

### Phase 3 — Playbooks HubSpot (2 sessions de 2h)
- 8 playbooks HubSpot
- Tag v0.3

### Phase 4 — Playbooks Lemlist (2 sessions de 2h)
- 6 playbooks Lemlist
- Tag v0.4

### Phase 5 — Skills restantes + références (1 session de 2h)
- Les 4 skills B2B restantes
- 5 références
- Tag v1.0 → publication GitHub + post LinkedIn

### Phase 6 — v1.1 socratique pure (Q3 2026)
- Skills socratiques pures (positionnement, stratégie Q, debrief formation)

---

## Workflow de prompt-type avec CC

### Pour produire une skill type "reprise depuis source"

```
Reprends le contenu de [skill source - je le colle ci-après].

Applique :
- agents/agent-skill-writer.md (méthode 7 étapes)
- shell/SHELL.md (la Coquille)
- ARCHITECTURE.md (couche concernée)

Produis :
1. Le SKILL.md dans skills/{nom-court}/SKILL.md
2. Hérite de la Coquille (pas de redondance)
3. Mode socratique intégré
4. Format de sortie standardisé

Ne commit pas tant que je n'ai pas validé.

[contenu source]
```

### Pour produire un playbook HubSpot/Lemlist

```
Produis le playbook : {nom-du-playbook}

Applique :
- playbooks/_TEMPLATE-playbook.md (structure standard)
- shell/SHELL.md (voix Kōeki)
- agents/agent-socratic-mode.md (pour le toggle socratique du playbook)

Cible : {HubSpot ou Lemlist} via MCP
Persona cible : non-techniciens (commerciaux/marketeurs PME)
Nombre de prompts visé : {X} dans le playbook

Contraintes :
- Chaque prompt cible des outils MCP réels
- Validation humaine systématique
- Variante "30 minutes" à la fin

Ne commit pas tant que je n'ai pas validé.
```

---

## Notes importantes

### Sur le maintien de ce manifest

Ce fichier doit être mis à jour à chaque commit majeur. Statuts à actualiser.

### Sur les statuts "TO DESIGN"

Avant de produire un "TO DESIGN", CC fait un mini-cadrage (3-5 questions à Sébastien) pour définir le périmètre exact.

### Sur la priorité

L'ordre de production recommandé suit le plan de release. Mais Sébastien peut piocher à sa main.

### Sur le repositionnement v2

Ce manifest a été restructuré après la première restitution de CC, qui avait correctement compris l'architecture mais sans capter l'importance centrale de HubSpot et Lemlist. La v2 met explicitement ces deux outils au cœur de la Couche 3, et passe la production de 4 à 14 playbooks pour atteindre l'objectif quantitatif (~150 prompts).