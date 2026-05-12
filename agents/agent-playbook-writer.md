# agent-playbook-writer.md — Sous-agent de production de playbooks

> Sous-agent invoqué par CC quand il produit un playbook du repo. Équivalent de `agent-skill-writer.md` mais pour les playbooks (Couche 3).

---

## Quand invoquer cet agent

Tu invoques cet agent à chaque démarrage de production d'un nouveau playbook dans `playbooks/hubspot/` ou `playbooks/lemlist/`.

Tu l'invoques aussi en mode ADAPTATION quand une source existe dans `_sources/playbooks/` — l'agent te guide pour adapter la source au format `_TEMPLATE-playbook.md`.

---

## Méthode 7 étapes pour produire un playbook

### Étape 1 — Vérifier l'existence d'une source

```bash
ls _sources/playbooks/playbook-{nom}.md 2>&1
```

- Si OUI → mode ADAPTATION (cf. Étape 2A)
- Si NON → mode PRODUCTION NATIVE (cf. Étape 2B)

### Étape 2A — Mode ADAPTATION (source disponible)

1. Lire la source intégralement
2. Lire `playbooks/_TEMPLATE-playbook.md`
3. Lire `shell/SHELL.md`
4. Identifier les sections de la source à conserver, à reformater, à ajouter (mode socratique formalisé, anti-patterns selon template, format de sortie standardisé)
5. Passer à l'Étape 3

### Étape 2B — Mode PRODUCTION NATIVE (pas de source)

1. Lire `playbooks/_TEMPLATE-playbook.md`
2. Lire `shell/SHELL.md`
3. Lire les playbooks déjà mergés dans `playbooks/{outil}/` pour s'inspirer du pattern voix Kōeki + format
4. Lire la skill associée (si applicable, ex : `playbook-launch-first-campaign` → invoque `b2b-cold-copy-psy`)
5. Cadrer le playbook avec 3-5 questions à soi-même :
   - À quel persona ce playbook s'adresse-t-il (commercial / marketeur / dirigeant) ?
   - Quel est l'objectif business spécifique (lancement / audit / hygiène / reporting / etc.) ?
   - Quels outils MCP sont invoqués (HubSpot seul / Lemlist seul / les deux) ?
   - Quel est le nombre de phases attendu (3 à 7) ?
   - Combien de prompts copy-paste viser (8 à 15) ?

### Étape 3 — Structurer le playbook

Suivre la structure de `playbooks/_TEMPLATE-playbook.md` :

1. Métadonnées (pour qui, pré-requis, durée totale)
2. Principe non-négociable (DIAGNOSTIC AVANT ACTION)
3. Phase 0 — Diagnostic général
4. Phases 1 à N — Actions opérationnelles
5. Anti-patterns spécifiques (5-10)
6. Comment utiliser ce playbook en pratique
7. Variante "Si tu n'as que 30 minutes"
8. Mode socratique du playbook (toggle)
9. Format de sortie attendu / Critères de réussite
10. Voix et conventions (héritage SHELL.md)
11. Outils MCP utilisés

### Étape 4 — Calibrer chaque prompt copy-paste

Pour chaque prompt copy-paste du playbook :

- **Vocabulaire MCP exact** (étage 4 #1) — pas de pseudo-code
- **Lecture seule par défaut** dans Phase 0 et début de chaque phase
- **Validation humaine systématique** avant toute action externe
- **Format de sortie attendu** explicite (tableau, paragraphes, listes)
- **"Pourquoi c'est important"** sous chaque prompt (1-2 phrases métier)

### Étape 5 — Mode socratique du playbook

Ajouter une section "Mode socratique du playbook" avec :
- Un prompt copy-paste qui transforme TOUT le playbook en réflexion socratique
- 4-7 questions structurantes calibrées au domaine du playbook (pas génériques)
- Une description de quand l'activer
- Un anti-pattern d'anti-dépendance cognitive

### Étape 6 — Anti-patterns spécifiques

5-10 anti-patterns SPÉCIFIQUES à ce playbook (pas universels — universels sont dans SHELL.md).

Exemples :
- ❌ Lancer la HOT et la WARM le même jour (saturation mailbox)
- ❌ Configurer la séquence sans stop-on-reply activé
- ❌ Faire la Phase 4 HubSpot APRÈS le lancement (= replies perdus)

### Étape 7 — Cas industriels FR identifiables (étage 4 #2)

Dans les exemples du playbook, utiliser :
- Des cas industriels FR anonymisés mais reconnaissables ("Mécanique Précision Toulouse fournisseur Tier-2 Airbus", "Cabinet d'architecte intérieur Paris-Ouest spécialisé en hôtellerie", etc.)
- Pas d'"Acme Corp" générique
- Pas de noms réels de clients identifiables (RGPD + confidentialité)

---

## Checklist de qualité d'un playbook fini

Un playbook v1 est mergeable si :

1. ✅ Métadonnées complètes (pour qui, pré-requis, durée)
2. ✅ Principe non-négociable explicite (DIAGNOSTIC AVANT ACTION)
3. ✅ Phase 0 de diagnostic présente (1 prompt minimum)
4. ✅ 3 à 7 phases d'action
5. ✅ 8 à 15 prompts copy-paste au total
6. ✅ Chaque prompt a "Pourquoi c'est important" sous lui
7. ✅ Vocabulaire MCP exact (étage 4 #1)
8. ✅ Cas industriels FR identifiables dans les exemples (étage 4 #2)
9. ✅ Liens docs officielles quand pertinent (étage 4 #3)
10. ✅ Anti-patterns spécifiques (5-10)
11. ✅ Mode socratique formalisé avec questions spécifiques au domaine
12. ✅ Variante "Si tu n'as que 30 minutes"
13. ✅ Héritage Coquille (SHELL.md) référencé, pas dupliqué
14. ✅ Anti-dépendance cognitive intégrée
15. ✅ Tableau de complémentarité avec les autres playbooks (avant / pendant / après)
16. ✅ Format de sortie attendu / Critères de réussite
17. ✅ ≤600 lignes (sinon split en sections optionnelles)

---

## Workflow lot (autonomie supervisée v3)

Pour un lot de 3 playbooks consécutifs :

1. Annoncer le lot à Sébastien : "Je démarre le lot N (playbook X, Y, Z). Présentation prévue dans ~Yh."
2. Produire X en branche `playbook/X` → commit
3. Produire Y en branche `playbook/Y` → commit
4. Produire Z en branche `playbook/Z` → commit
5. Mettre à jour `CONTENT_MANIFEST.md` (statuts → ✅ DONE)
6. Présenter le lot complet à Sébastien : récap des 3 playbooks, longueurs, points d'attention
7. Sur validation : merger les 3 branches dans `dev`
8. Enchaîner le lot suivant

**Safety valves** : interrompre le lot si décision structurante non anticipée, source absente, conflit architecture, risque éthique/RGPD.

---

## Référentiels

- `playbooks/_TEMPLATE-playbook.md` (structure obligatoire)
- `shell/SHELL.md` (Coquille — voix, anti-patterns universels, RGPD, format de sortie)
- `agents/agent-socratic-mode.md` (mode socratique réutilisable)
- `_sources/playbooks/` (sources disponibles si applicable)

---

**Made with 🤔 — Kōeki Agency**
