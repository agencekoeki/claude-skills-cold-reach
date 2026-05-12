# CONTENT_MANIFEST.md — Roadmap du repo (v3 — autonomie supervisée par lot)

> Liste structurée détaillée de tout ce qui doit aller dans le repo. Sert de feuille de route pour CC. Statuts à actualiser en fin de chaque lot.
>
> **v3** : passage au mode lots avec autonomie supervisée. Détail par playbook avec source disponible ou non. Intégration étage 4.

---

## Légende

- ✅ **DONE** : produit, validé, mergé sur `main`
- 🚧 **WIP** : en cours dans une branche
- 📝 **SOURCE** : source matière première disponible dans `_sources/`, à adapter
- 💡 **NATIVE** : à produire from scratch (mode PRODUCTION NATIVE via agent-playbook-writer)
- ⏸️ **PAUSED** : démarré puis suspendu

---

## Vue d'ensemble v1.0

| Couche | Composants | Cible v1.0 | Effort CC estimé |
|---|---|---|---|
| 0 — Fondations | 12 fichiers | ✅ DONE | — |
| 1 — Skills B2B | 7 skills | 1 WIP (cold-copy-psy) + 6 à produire | 25-30 prompts CC |
| 2 — Méta-prompts | 2 méta-prompts | 0/2 | 6-8 prompts CC |
| 3 — Playbooks HubSpot | 8 playbooks | 0/8 (3 SOURCE disponibles, 5 NATIVE) | 20-25 prompts CC |
| 3 — Playbooks Lemlist | 6 playbooks | 0/6 (1 SOURCE disponible, 5 NATIVE) | 18-22 prompts CC |
| 4 — Références | 5 références | 0/5 | 8-10 prompts CC |
| **TOTAL** | **28 composants** | | **~80-100 prompts CC** |

---

## Couche 0 — Fondations ✅ DONE

| Fichier | Statut | Note |
|---|---|---|
| `README.md` v2 | ✅ DONE | Repositionné HubSpot+Lemlist |
| `CLAUDE.md` v3 | ✅ DONE | Mode autonomie supervisée par lot + étage 4 |
| `ARCHITECTURE.md` | ✅ DONE | 4 couches + Coquille/Hub |
| `CONTENT_MANIFEST.md` v3 | ✅ DONE | Ce fichier |
| `CONTRIBUTING.md` | ✅ DONE | — |
| `LICENSE` | ✅ DONE | MIT |
| `CHANGELOG.md` | ✅ DONE | Keep a Changelog FR |
| `.gitignore` | ✅ DONE | — |
| `shell/SHELL.md` | ✅ DONE | Coquille v1.0 |
| `agents/agent-skill-writer.md` | ✅ DONE | — |
| `agents/agent-skill-reviewer.md` | ✅ DONE | — |
| `agents/agent-skill-tester.md` | ✅ DONE | — |
| `agents/agent-socratic-mode.md` | ✅ DONE | — |
| `agents/agent-playbook-writer.md` | ✅ DONE | **NOUVEAU v3** |
| `evals/EVAL_FRAMEWORK.md` | ✅ DONE | — |
| `playbooks/_TEMPLATE-playbook.md` | ✅ DONE | — |
| `_sources/playbooks/README.md` | ✅ DONE | **NOUVEAU v3** |
| `_sources/playbooks/playbook-setup-crm-outreach.md` | 📝 À récupérer auprès Sébastien (conv antérieure) | |
| `_sources/playbooks/playbook-setup-lemlist-outreach.md` | ✅ DONE | Produit cette session |
| `_sources/playbooks/playbook-launch-first-campaign-hubspot.md` | ✅ DONE | Produit cette session |

---

## Couche 1 — Skills B2B (7 skills)

| Skill | Statut | Effort estimé | Notes |
|---|---|---|---|
| `skills/b2b-cold-copy-psy/` | 🚧 WIP P3-P8 | 4-5 prompts CC restants | Lot 1 — finition en cours |
| `skills/hubspot-pipeline-b2b/` | 💡 NATIVE | 4 prompts CC | Lot 3 |
| `skills/lemlist-deliverability/` | 🚧 WIP (en attente validation Sébastien) | 0 prompts CC restants | Lot 4 — production NATIVE COMPILÉ AUTONOME livrée. SKILL.md 216 lignes + 3 references/ + evals.json. Branche `skill/lemlist-deliverability`. Tests P5 best-effort : +50 pts vs baseline. |
| `skills/b2b-personas-jtbd/` | 💡 NATIVE | 4 prompts CC | Lot 5 |
| `skills/b2b-lead-magnet/` | 💡 NATIVE | 4 prompts CC | Lot 5 |
| `skills/b2b-reply-handling/` | 💡 NATIVE | 4 prompts CC | Lot 6 |
| `skills/lemlist-audit-campagne/` | 💡 NATIVE | 4 prompts CC | Lot 6 |

Pour chaque skill : SKILL.md + references/ (si applicable) + evals/evals.json + commit en branche `skill/{nom}`.

Brief commun pour toutes les skills (à appliquer en autonomie pour chaque) :
- Matière première : compilée par Sébastien (ou via past chats)
- Structure : agent-skill-writer.md
- 13 critères de qualité
- Mode socratique calibré SPÉCIFIQUE au domaine (pas générique)
- Étage 4 : vocabulaire MCP exact, cas FR identifiables, evals nominatifs

---

## Couche 2 — Méta-prompts (2 méta-prompts)

| Méta-prompt | Statut | Effort | Notes |
|---|---|---|---|
| `meta-prompts/meta-prompt-hubspot-skill-creator.md` | 💡 NATIVE | 3-4 prompts CC | Lot 7 |
| `meta-prompts/meta-prompt-lemlist-skill-creator.md` | 💡 NATIVE | 3-4 prompts CC | Lot 7 |

Spécification : un méta-prompt qui interview l'utilisateur sur sa configuration HubSpot/Lemlist + lit son compte via MCP + génère une skill custom calibrée sur son contexte.

---

## Couche 3 — Playbooks HubSpot (8 playbooks)

| Playbook | Statut | Source | Effort | Lot |
|---|---|---|---|---|
| `playbooks/hubspot/playbook-setup-crm-outreach.md` | 📝 SOURCE | `_sources/playbooks/playbook-setup-crm-outreach.md` (à récupérer) | 2 prompts CC | Lot 8 |
| `playbooks/hubspot/playbook-launch-first-campaign.md` | 📝 SOURCE | `_sources/playbooks/playbook-launch-first-campaign-hubspot.md` | 2 prompts CC | Lot 8 |
| `playbooks/hubspot/playbook-weekly-pipeline-review.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 8 |
| `playbooks/hubspot/playbook-list-segmentation-icp.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 8 |
| `playbooks/hubspot/playbook-deal-pipeline-design.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 9 |
| `playbooks/hubspot/playbook-reporting-monthly.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 9 |
| `playbooks/hubspot/playbook-data-quality-fix.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 9 |
| `playbooks/hubspot/playbook-buying-committee-tracking.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 9 |

---

## Couche 3 — Playbooks Lemlist (6 playbooks)

| Playbook | Statut | Source | Effort | Lot |
|---|---|---|---|---|
| `playbooks/lemlist/playbook-setup-lemlist-outreach.md` | 📝 SOURCE | `_sources/playbooks/playbook-setup-lemlist-outreach.md` | 2 prompts CC | Lot 10 |
| `playbooks/lemlist/playbook-launch-first-campaign.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 10 |
| `playbooks/lemlist/playbook-audit-campaign-deep.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 10 |
| `playbooks/lemlist/playbook-deliverability-rescue.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 11 |
| `playbooks/lemlist/playbook-ab-testing-systematic.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 11 |
| `playbooks/lemlist/playbook-lookalike-from-customers.md` | 💡 NATIVE | — | 3-4 prompts CC | Lot 11 |

---

## Couche 4 — Références méthodologiques (5 références)

| Référence | Statut | Effort | Lot |
|---|---|---|---|
| `references/reference-jtbd-strategyn.md` | 💡 NATIVE | 1-2 prompts CC | Lot 12 |
| `references/reference-rgpd-b2b-france.md` | 💡 NATIVE | 1-2 prompts CC | Lot 12 |
| `references/reference-buying-committee-industrial.md` | 💡 NATIVE | 1-2 prompts CC | Lot 12 |
| `references/reference-cold-email-benchmarks-2026.md` | 💡 NATIVE | 1-2 prompts CC | Lot 12 |
| `references/reference-frameworks-cold-copy.md` | 💡 NATIVE | 1-2 prompts CC | Lot 12 |

---

## Plan de lots autonomie supervisée

| Lot | Composants | Branche | Validation Sébastien |
|---|---|---|---|
| **Lot 1** | cold-copy-psy P3-P8 | skill/b2b-cold-copy-psy | ✅ validation lot |
| **Lot 2** | Système playbooks (CLAUDE.md v3 + manifest v3 + agent-playbook-writer + _sources/) | docs/system-playbooks-v3 | ✅ validation lot |
| **Lot 3** | hubspot-pipeline-b2b | skill/hubspot-pipeline-b2b | ✅ validation lot |
| **Lot 4** | lemlist-deliverability | skill/lemlist-deliverability | ✅ validation lot |
| **Lot 5** | b2b-personas-jtbd + b2b-lead-magnet | skill/{nom} chacune | ✅ validation lot |
| **Lot 6** | b2b-reply-handling + lemlist-audit-campagne | skill/{nom} chacune | ✅ validation lot |
| **Lot 7** | 2 méta-prompts | meta-prompt/{nom} chacun | ✅ validation lot |
| **Lot 8** | 4 playbooks HubSpot batch 1 (setup, launch, weekly, segmentation) | playbook/{nom} chacun | ✅ validation lot |
| **Lot 9** | 4 playbooks HubSpot batch 2 (deal-pipeline, reporting, data-quality, buying-committee) | playbook/{nom} chacun | ✅ validation lot |
| **Lot 10** | 3 playbooks Lemlist batch 1 (setup, launch, audit-deep) | playbook/{nom} chacun | ✅ validation lot |
| **Lot 11** | 3 playbooks Lemlist batch 2 (deliverability-rescue, ab-testing, lookalike) | playbook/{nom} chacun | ✅ validation lot |
| **Lot 12** | 5 références méthodologiques | reference/{nom} chacune | ✅ validation lot |

12 lots, validation Sébastien en checkpoints groupés.

---

## Notes critiques pour CC

### Sur les sources playbooks

- `_sources/playbooks/playbook-setup-crm-outreach.md` n'est pas encore dans le repo (Sébastien doit le récupérer depuis une conv antérieure ou le coller). En attendant, le playbook HubSpot setup attend en attente. Si Sébastien le passe en cours de lot 8, l'intégrer.

### Sur l'autonomie

- Validation **par lot**, pas par prompt. Tu enchaînes en autonomie dans un lot.
- Safety valves : interrompre si décision structurante non anticipée, source absente, conflit architecture, risque éthique/RGPD.
- En dehors des safety valves, va jusqu'au bout du lot avant validation.

### Sur l'étage 4

- À chaque composant : vocabulaire MCP exact, cas FR identifiables, liens docs officielles, evals nominatifs.
- Cohérence avec mémoire perso 4.