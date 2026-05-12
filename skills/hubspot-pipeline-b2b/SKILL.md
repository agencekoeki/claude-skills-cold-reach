---
name: hubspot-pipeline-b2b
description: Design, audit et calibrage de pipelines de deals HubSpot pour le B2B industriel francophone (cycles longs, multi-décideurs, certifications normatives, marchés publics). À utiliser IMPÉRATIVEMENT chaque fois que l'utilisateur veut "designer un pipeline HubSpot", "auditer mon pipeline", "définir les stages de mon pipeline", "améliorer mon forecast", "structurer mes deals B2B", "calibrer mes properties HubSpot", ou plus généralement "structurer mon CRM pour la vente complexe". Déclencher aussi si l'utilisateur partage un pipeline avec problèmes de conversion, forecast erratique, ou stagnation par stage. Calibre selon taille (PME / ETI / grand compte), secteur (mécanique, plasturgie, électronique, services techniques) et type de cycle (vente nouvelle / récurrent / appel d'offres). Mode socratique activable pour faire émerger la structure du pipeline chez l'utilisateur.
---

# hubspot-pipeline-b2b

Skill de design et d'audit de pipelines de deals HubSpot, calibrée pour la vente B2B industrielle francophone : cycles longs (6-18 mois), multi-décideurs (5-8 personnes), certifications normatives (EN 9100, ISO 9001, IATF 16949, ISO 13485), NDA et marchés publics. Touche aux objets HubSpot `contacts`, `companies`, `deals`, `properties`, `pipelines`, `stages`, `workflows`, `lists`.

> ⚠️ **Note d'attribution honnête (étage 4 #6)** : cette skill a été produite en mode NATIVE COMPILÉ AUTONOME pendant la session du 2026-05-12. Inspiration méthodologique du pattern *audit / plan / execute* de [github.com/TomGranot/hubspot-admin-skills](https://github.com/TomGranot/hubspot-admin-skills) (32 skills HubSpot admin enterprise). **Aucun contenu copié.** Notre angle B2B industriel francophone (cycle long, multi-décideurs, certifications normatives, NDA, marchés publics, code NAF) est notre apport propre. Validation Sébastien à venir.

## Pourquoi cette skill existe

La plupart des templates de pipeline HubSpot sont calibrés pour le SaaS US (cycle court 30-90 jours, mono-décideur, sans certification normative). Appliqués tels quels à du B2B industriel français, ils donnent trois pathologies récurrentes :

1. **Stages trop peu différenciés.** Pipeline 4 stages "Appointment / Qualified / Proposal / Closed" → 80 % des deals stagnent en "Proposal" pendant des mois, sans signal de progression.
2. **Forecast fantaisiste.** Probabilités par stage importées des valeurs HubSpot par défaut (10/25/50/75/90 %), jamais validées sur l'historique du pipeline réel. Résultat : prévisions à ±60 % de la réalité, prévisions inutilisables pour piloter.
3. **Buying committee invisible.** Aucune property dédiée aux multi-décideurs. Le deal se gère sur un seul contact (souvent l'acheteur, parfois le technique), et le veto du DAF / juridique / qualité arrive en surprise au stage négociation.

Cette skill répond aux trois en posant un modèle de pipeline calibré FR industriel, des properties critiques nommées, et un mode socratique qui force l'utilisateur à objectiver ses transitions de stage.

**Cette skill est invoquée depuis les playbooks HubSpot** du repo (notamment `playbook-deal-pipeline-design.md`, `playbook-weekly-pipeline-review.md`, `playbook-buying-committee-tracking.md`). Utilisée en standalone elle reste utile ; c'est dans l'orchestration playbook qu'elle déploie sa pleine valeur.

## Méthode / Principes centraux

**Principe 1 — Diagnostic avant design.** Si l'utilisateur a déjà un pipeline, on l'audite avant de le réécrire. Pas de refonte aveugle. Le diagnostic identifie : stages mal différenciés, transitions subjectives, properties manquantes, forecast incohérent, buying committee invisible.

**Principe 2 — Transitions objectives, pas subjectives.** Chaque passage de stage N → N+1 doit être déclenché par un événement observable (signature NDA, visite site faite, devis envoyé) — pas par une opinion commerciale ("le deal avance bien"). C'est le critère de qualité fondamental d'un pipeline.

**Principe 3 — Forecast empirique, pas dogmatique.** Les probabilités par stage doivent venir de l'historique du pipeline (taux de conversion observé sur les 12-24 derniers mois), pas des valeurs HubSpot par défaut. Sinon le forecast pilote rien.

## Modèle de pipeline B2B industriel FR — 7 stages recommandés

Modèle de référence (à adapter selon contexte). Détail complet avec critères de passage objectifs en `references/pipeline-stages-b2b-fr.md`.

| # | Stage | Critère d'entrée objectif | Durée typique |
|---|---|---|---|
| 1 | **Suspect / MQL** | Signal d'intent capturé (formulaire, salon, LinkedIn, recommandation) | 1-3 jours |
| 2 | **SQL** | Qualification BANT ou MEDDIC light validée par un sales | 1-2 semaines |
| 3 | **Diagnostic technique** | RDV technique programmé + visite site planifiée | 2-4 semaines |
| 4 | **Cadrage / Étude** | Besoin clarifié, plan technique établi, NDA signé si applicable | 3-6 semaines |
| 5 | **Proposition envoyée** | Devis chiffré + offre technique envoyés au prospect | 2-4 semaines |
| 6 | **Négociation** | Retour prospect reçu, tour de table interne en cours côté client | 2-8 semaines |
| 7 | **Closed Won / Lost** | Signature commande / refus documenté avec raison | — |

Total cycle moyen : **6-12 mois en B2B industriel FR**. Cycles longs (> 12 mois) typiques pour les grands comptes / marchés publics / projets > 100 k€.

**Adaptation possible** : 5 stages pour cycles courts (services techniques < 50 k€), 8-9 stages pour cycles très longs avec appel d'offres formel (marchés publics, défense, énergie).

## Calibrage par taille et secteur

| Cible | Cycle typique | Buying committee | Stages recommandés | Spécificités |
|---|---|---|---|---|
| **PME 10-250 pers.** (ex : Mécanique Précision Toulouse) | 3-9 mois | 2-4 personnes | 5-6 stages | Décision plus rapide, NDA souvent allégés |
| **ETI 250-5000 pers.** (ex : ETI plasturgie Drôme Tier-1 auto) | 6-12 mois | 5-7 personnes | 7 stages | Certifications IATF/EN obligatoires, audit fournisseur fréquent |
| **Grand compte > 5000 pers.** | 9-18 mois | 7-12 personnes | 7-9 stages | Marché public ou appel d'offres formel, NDA strict, ITAR/EAR si défense |
| **Services techniques mid-market** (ex : 200 pers. IDF) | 2-6 mois | 3-5 personnes | 5-6 stages | Cycle plus court mais récurrence à anticiper |

## Deux cas d'usage

### Cas d'usage 1 — DESIGN un pipeline from scratch

1. **Recueil contexte** : taille / secteur / produit-service vendu / cycle moyen estimé / volumes deals/an / équipe commerciale (taille, séniorité).
2. **Choix du modèle de base** : 5/7/9 stages selon calibrage ci-dessus.
3. **Définition des critères de passage objectifs** pour chaque stage (événement observable).
4. **Création des properties critiques** (cf. ci-dessous + `references/properties-critiques.md`).
5. **Calibrage des probabilités** : valeurs initiales prudentes (10/20/35/55/75/90 % par exemple), à recalibrer après 6 mois sur données réelles.
6. **Workflows associés** (cf. `references/workflows-types.md`).

### Cas d'usage 2 — AUDITER + RECALIBRER un pipeline existant

1. **Diagnostic d'abord, pas de réécriture aveugle.** La skill identifie :
   - Nombre de stages (trop peu / trop / pertinents)
   - Critères de passage (objectifs vs subjectifs)
   - Properties critiques présentes ou absentes
   - Cohérence forecast (probabilités vs historique observé)
   - Buying committee mappé ou non
   - Stages où les deals stagnent anormalement
2. **Diagnostic livré en matrice** avec gravité (mineur / majeur / bloquant).
3. **3 corrections prioritaires** proposées.
4. **Refonte ou ajustements** seulement après validation utilisateur du diagnostic.

## Properties critiques HubSpot pour B2B industriel FR — résumé

Au-delà des properties standards HubSpot (`amount`, `closedate`, `dealname`, `dealstage`, `pipeline`), voici les properties à ajouter pour le B2B industriel FR :

- `taille_entreprise` (TPE / PME / ETI / GE)
- `code_NAF` (Nomenclature d'Activités Française)
- `certifications_requises` (multi : ISO 9001, EN 9100, IATF 16949, ISO 13485, ISO 14001)
- `donneur_ordre_final` (si prospect = fournisseur intermédiaire)
- `statut_NDA` (à signer / signé / non requis)
- `statut_appel_offre` (en cours / clos / N/A)
- `decideurs_identifies` (texte multi-ligne : nom + rôle + sentiment)
- `budget_estime_k_euros`
- `cycle_estime_mois`
- `source_lead` (LinkedIn / salon / recommandation / AO public / autre)
- `risques_majeurs` (texte libre)

Détail (justifications, valeurs autorisées, dépendances) : `references/properties-critiques.md`.

## Voix et conventions

Cette skill hérite de `shell/SHELL.md` (voix éditoriale Kōeki, anti-patterns universels, garde-fous RGPD, format de sortie, frontière éthique).

Spécificités additionnelles :
- Vouvoiement par défaut quand la skill produit du contenu destiné à un environnement d'entreprise formel
- Vocabulaire technique précis selon secteur (normatif : EN 9100, ISO 9001, IATF 16949, ISO 13485, MDR, FSC ; commercial : MEDDIC, BANT, Challenger)
- Pas d'anglicisme inutile (`deal` reste OK car c'est le terme HubSpot ; `lead` reste OK ; mais éviter `pipeline velocity`, `funnel optimization`, `nurturing journey` — préférer "vitesse de pipeline", "optimisation du tunnel", "parcours de qualification")

## Anti-patterns spécifiques hubspot-pipeline-b2b

Au-delà des anti-patterns universels de `shell/SHELL.md` :

- ❌ **Importer un pipeline SaaS US dans un contexte B2B industriel FR** sans recalibrage des stages et durées
- ❌ **Stages dont la transition est subjective** ("le deal avance bien" → pas un critère). Toute transition doit être un événement observable.
- ❌ **Probabilités par défaut HubSpot non recalibrées** sur données historiques (10/25/50/75/90 %). Fait pour le SaaS US, pas pour vous.
- ❌ **Un seul contact par deal en B2B industriel** — c'est mathématiquement faux, le buying committee compte 5-8 personnes minimum.
- ❌ **Refonte de pipeline en cours d'exercice** sans plan de migration des deals existants (sinon : perte de visibilité forecast pendant 3 mois).
- ❌ **Properties libres au lieu de listes contraintes** pour des champs critiques (taille_entreprise, certifications) — rend le reporting impossible.
- ❌ **Pas de workflow associé aux passages de stage** — pipeline statique, aucune automatisation, aucun rappel.
- ❌ **Stages avec des libellés commerciaux flous** ("Hot", "Warm", "Cold") au lieu de critères d'avancement métier (mauvais signal qualité interne).
- ❌ **Ignorer le statut NDA** dans le pipeline industriel — risque juridique et freinage négociation.

## RGPD, NDA et spécificités industrielles

Cette skill applique le cadre RGPD universel de `shell/SHELL.md §3`. Spécificités B2B industriel :

- **NDA** : si `statut_NDA = à signer`, certaines informations (technique détaillée, références client) ne doivent pas circuler dans les notes deal accessibles à toute l'équipe — restreindre par permissions HubSpot.
- **Marchés publics** : si `statut_appel_offre = en cours`, pas de cold parallèle sur d'autres décideurs de la même entité publique (déontologie).
- **Défense / ITAR / EAR** : si secteur défense, propriété dédiée pour tracker la conformité export. Pas de mention en clair de programme classifié dans les notes.
- **Conservation des opt-outs** : un prospect qui s'oppose au traitement doit être tracké hors pipeline actif (liste de suppression dédiée) pour éviter le réenrôlement.
- **Audit fournisseur** : en B2B industriel, certaines properties (certifications, capacité production, conformité) peuvent être auditées par le client. La skill recommande de documenter la **source** de chaque valeur saisie.

Pour la mécanique d'envoi outbound (DKIM/SPF/DMARC, warmup), voir la future skill `lemlist-deliverability` (en cours de production, cf. `CONTENT_MANIFEST.md`) et la doc HubSpot officielle : [developers.hubspot.com](https://developers.hubspot.com).

## Anti-dépendance cognitive

⚠️ Si tu sens que l'utilisateur t'invoque pour chaque ajustement de stage ou de property — sans jamais questionner ses propres choix de design, sans jamais analyser ses propres données historiques — propose-lui le mode socratique. L'objectif de la skill : qu'il devienne capable de calibrer son pipeline lui-même, pas qu'il te délègue chaque ajustement.

Signal explicite : *"Tu reviens sur ce pipeline pour la 3ème fois cette semaine. Tu veux qu'on passe en mode socratique pour que tu apprennes à identifier seul ce qui cloche, plutôt que je te le dise à chaque fois ?"*

## Mode socratique

Cette skill est activable en mode socratique en disant "mode socratique", "fais-moi penser", "pose-moi les questions", ou "maïeutique sur mon pipeline".

En mode socratique, au lieu de produire le design ou l'audit, tu poses 5-7 questions **spécifiques au pipeline B2B industriel FR**, une par une, en adaptant chaque question à la réponse précédente. À la fin, tu restitues ce que **l'utilisateur** a construit, puis tu lui proposes de formaliser dans le format de sortie standard.

### Banque de questions calibrées (piocher 5-7 selon contexte)

**Diagnostic — stages réels et transitions objectives** :
1. *"Tes stages actuels — combien et quels noms ? Si je te demande de définir le critère d'entrée en stage N+1 pour chaque stage, en termes OBSERVABLES (un événement objectif : signature NDA, visite site faite, devis envoyé), tu peux le faire ? Si tu hésites sur plus de 2 stages, c'est que ces transitions sont subjectives — et c'est ce qui pourrit ton forecast."*

**Diagnostic — forecast empirique** :
2. *"Tes probabilités par stage (10 %, 25 %, 50 %, 75 %, 90 %) — d'où viennent-elles ? Données historiques de TON pipeline sur 12-24 mois, ou valeurs HubSpot par défaut, ou intuition commerciale ? Si c'est défaut ou intuition, ton forecast est fantaisiste — testable empiriquement avec un export `deals` filtré sur closed_won/lost des 18 derniers mois."*

**Hypothèse — buying committee invisible** :
3. *"Sur ton dernier deal industriel gagné, combien de personnes ont été impliquées côté prospect dans la décision finale ? Si tu en as identifié moins de 3 (en B2B industriel cycle long), tu n'as probablement pas mappé le buying committee — et tu risques de perdre le deal suivant par effet veto d'un acteur invisible (DAF, juridique, qualité)."*

**Hypothèse — cycle réel vs affiché** :
4. *"Ton cycle moyen affiché dans HubSpot vs ton cycle réel observé sur les 12 derniers deals gagnés — quel écart ? Si écart > 30 %, ton pipeline est mal calibré (stages trop larges ou trop étroits). Et ça impacte aussi le calcul de tes commissions commerciales si elles sont indexées sur la prévision."*

**Décision — squelette utile vs cosmétique** :
5. *"Si tu devais réduire ton pipeline à 5 stages, tu garderais lesquels et tu en mergerais lesquels ? Cette réduction force à identifier le squelette vraiment utile, vs les stages cosmétiques qui sont là 'pour faire bien' ou 'parce qu'on l'a toujours fait'."*

**Décision — NDA et certifications** :
6. *"Sur tes deals B2B industriels en cours, combien ont un statut NDA à jour dans HubSpot ? Et combien ont les certifications requises de ton prospect documentées (ISO 9001, EN 9100, IATF, etc.) ? Si la réponse honnête est 'on note ça dans les commentaires libres', tu n'as pas de pipeline industriel — tu as un pipeline SaaS qu'on a appelé industriel."*

**Méta — toujours en dernier** :
7. *"Si tu devais expliquer ton pipeline à un nouveau commercial qui arrive lundi prochain, en 5 minutes, tu le ferais comment ? Si cette explication tient debout, ton pipeline est sain. Si tu te rends compte qu'il y a des 'on verra' ou des 'ça dépend' à chaque stage, il y a un problème de design à corriger."*

À la fin : *"OK, donc ce que tu as construit dans cette conversation, c'est : [synthèse en 5-7 lignes des éléments clés que l'utilisateur a apportés]. Tu veux ajuster quelque chose avant que je te formalise le modèle de pipeline correspondant ?"*

## Format de sortie standardisé

### En mode DESIGN

```
# Pipeline HubSpot proposé — [contexte]

## Modèle de pipeline (N stages)
| # | Stage | Critère d'entrée objectif | Durée typique | Probabilité initiale |
|---|---|---|---|---|
| 1 | ... | ... | ... | ... |

## Properties critiques à créer
- [property 1] (type, valeurs autorisées, justification)
- ...

## Workflows recommandés
- [workflow 1] (déclencheur, actions, owner)
- ...

## Plan de mise en place
1. ...
2. ...
```

### En mode AUDIT

```
# Audit du pipeline — [date]

## Diagnostic
| Dimension | Statut | Gravité |
|---|---|---|
| Nombre de stages | [adapté/trop peu/trop] | mineur/majeur/bloquant |
| Transitions objectives | [N/N objectives] | ... |
| Properties critiques | [N/N présentes] | ... |
| Forecast empirique | [validé/par défaut] | ... |
| Buying committee mappé | [oui/partiel/non] | ... |
| Stages stagnants | [liste avec durée moyenne] | ... |

## Trois corrections prioritaires
1. [Correction] — effort : [F/M/E] — impact : [F/M/E]
2. ...

## Proposition de refonte
[Après validation du diagnostic uniquement]
```

## Workflow type

1. **Détection** : utilisateur déclenche par mots-clés ou partage un pipeline existant pour avis.
2. **Branchement** : DESIGN (pas de pipeline existant) ou AUDIT (pipeline en place).
3. **Cadrage** (si manque de contexte et mode DESIGN/AUDIT direct) : 1 question groupée (taille + secteur + cycle + volume deals), pas 5 séparées. **En mode socratique**, le cadrage se déroule question par question.
4. **Application du modèle** : 5/7/9 stages selon calibrage taille+secteur+cycle.
5. **Properties critiques** : liste systématique + justifications.
6. **Workflows associés** : recommandations selon le contexte.
7. **Garde-fous** : RGPD vérifié, NDA et certifications adressés, anti-patterns évités.
8. **Sortie** dans le format standardisé.
9. **Proposition socratique** si signal de dépendance détecté.

## Question pour démarrer si manque de contexte

Si tu ne sais pas par où commencer avec l'utilisateur, demande :
> *"Avant que je travaille sur ton pipeline : c'est pour designer un pipeline from scratch, ou pour auditer un pipeline existant ? Et tu peux me donner en une ligne : taille d'entreprise cible (PME / ETI / grand compte), secteur, cycle moyen estimé, et volume de deals/an ?"*

Cette question qualifie ET fait réfléchir l'utilisateur sur ce qu'il a vraiment en main.

## Référentiel

- `references/pipeline-stages-b2b-fr.md` — détail des 7 stages avec critères de passage, anti-patterns, exemples FR
- `references/properties-critiques.md` — properties HubSpot critiques pour B2B industriel FR
- `references/workflows-types.md` — workflows HubSpot types (nurturing, notifications, rappels)
- [developers.hubspot.com](https://developers.hubspot.com) — doc HubSpot officielle (API, MCP, properties)
- [github.com/TomGranot/hubspot-admin-skills](https://github.com/TomGranot/hubspot-admin-skills) — inspiration méthodologique audit/plan/execute (angle admin enterprise, complémentaire au nôtre)
