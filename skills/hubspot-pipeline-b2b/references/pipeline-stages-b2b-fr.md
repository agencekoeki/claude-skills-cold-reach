# Pipeline B2B industriel FR — détail des 7 stages

> Référence chargée à la demande par la skill `hubspot-pipeline-b2b`. Détail des 7 stages du modèle de référence : critères de passage objectifs, anti-patterns, exemples FR par secteur.

---

## Sommaire

- [Stage 1 — Suspect / MQL](#stage-1)
- [Stage 2 — SQL](#stage-2)
- [Stage 3 — Diagnostic technique](#stage-3)
- [Stage 4 — Cadrage / Étude](#stage-4)
- [Stage 5 — Proposition envoyée](#stage-5)
- [Stage 6 — Négociation](#stage-6)
- [Stage 7 — Closed Won / Lost](#stage-7)
- [Adaptations possibles](#adaptations)

---

## Stage 1 — Suspect / MQL

### Critère d'entrée objectif

Un signal d'intent observable a été capturé. Pas une intuition.

Sources valides :
- Soumission formulaire site web (avec consentement RGPD)
- Inscription événement / salon professionnel
- Téléchargement d'un livre blanc / lead magnet
- Recommandation explicite par un client existant
- Réponse à un cold légitime (Lemlist, LinkedIn outreach)
- Mention publique sur LinkedIn / press d'un sujet pertinent

Sources **non valides** :
- Carte de visite ramassée sans interaction
- Email scrapé sans consentement
- Liste achetée sans certification d'opt-in

### Properties à renseigner à ce stage

- `source_lead` (obligatoire — listing fini de sources autorisées)
- `taille_entreprise` (estimée si pas confirmée)
- `code_NAF` (à compléter automatiquement via enrichissement)
- `email` (pro, nominatif — pas `info@`/`contact@`)

### Critère de sortie vers Stage 2

Confirmation du Sales (humain) que le contact est qualifiable. Sinon, disqualification → liste "MQL disqualifiés".

### Durée typique

1 à 3 jours (max 1 semaine — au-delà, le signal s'éteint).

### Anti-patterns

- ❌ Considérer un MQL comme "déjà chaud" — il faut une qualification humaine
- ❌ Renseigner `source_lead = autre` systématiquement (perte de visibilité ROI)
- ❌ Activer un workflow d'emails outbound automatique avant qualification sales

---

## Stage 2 — SQL

### Critère d'entrée objectif

Qualification BANT (Budget, Authority, Need, Timeline) ou MEDDIC light validée par un commercial humain.

Pour le B2B industriel FR cycle long, la qualification minimale :
- **Besoin** identifié et exprimé (pas juste curiosité)
- **Décideur identifié** (au moins un — pas forcément le seul)
- **Budget** dans l'ordre de grandeur (même approximatif)
- **Calendrier** ouvert (pas "dans 3 ans peut-être")

### Properties à renseigner

- `budget_estime_k_euros` (ordre de grandeur OK : 50 / 100 / 250 / 500 / 1000+)
- `decideur_principal` (nom + fonction)
- `cycle_estime_mois`
- `besoin_clarifie` (texte libre, 2-3 lignes)
- `concurrents_identifies` (texte libre — qui d'autre est consulté ?)

### Critère de sortie vers Stage 3

RDV technique programmé (avec date) + accord pour visite site / démonstration.

### Durée typique

1 à 2 semaines après le passage MQL → SQL.

### Anti-patterns

- ❌ Passer en SQL sans validation humaine ("qualification automatique" par score) — fausse qualification, deal pourri
- ❌ Renseigner `budget_estime_k_euros = 0` ou laisser vide — perd la visibilité forecast

### Exemple FR

**Mécanique Précision Toulouse** (PME 80 personnes, Tier-2 Airbus) reçoit un MQL via LinkedIn (post sur le déficit soudeurs EN ISO 9606-1). Le sales appelle, valide : besoin = recrutement + formation soudeurs, budget = 30-50 k€/an récurrent, décideur = directeur production. Passage en SQL.

---

## Stage 3 — Diagnostic technique

### Critère d'entrée objectif

Date et lieu du RDV technique programmés (visite site, ou Visio technique structurée si distance).

### Properties à renseigner

- `date_rdv_technique`
- `participants_rdv` (nom + rôle, multi-lignes)
- `compte_rendu_rdv` (texte libre, lien doc partagé)
- `besoin_confirme_technique` (oui/non/partiel)

### Critère de sortie vers Stage 4

Compte-rendu de visite validé + accord pour étude/cadrage approfondi.

### Durée typique

2 à 4 semaines (le temps de programmer la visite + faire le CR).

### Anti-patterns

- ❌ Passer en stage suivant sans compte-rendu écrit (perte de mémoire deal, surtout si turnover commercial)
- ❌ Visite technique faite par le sales seul sans expert technique (signaux d'erreur passés inaperçus)

### Exemple FR

**ETI plasturgie Drôme** (Tier-1 automobile, 380 personnes). RDV technique sur site avec le responsable qualité + un ingénieur procédé. CR : besoin = audit + recertification IATF 16949, 18 sites à couvrir, budget enveloppe ~250 k€. Passage en cadrage.

---

## Stage 4 — Cadrage / Étude

### Critère d'entrée objectif

Plan technique établi + NDA signé si applicable (et obligatoirement signé si certifications normatives ou propriété intellectuelle en jeu).

### Properties à renseigner

- `statut_NDA` (signé / non requis)
- `plan_technique` (lien doc)
- `decideurs_identifies` (étoffer la liste — c'est LE moment où le buying committee se révèle)
- `risques_majeurs` (texte libre)
- `concurrents_identifies` (mise à jour si nouveaux entrants)

### Critère de sortie vers Stage 5

Devis chiffré envoyé OU pré-proposition technique envoyée OU réponse à appel d'offres soumise.

### Durée typique

3 à 6 semaines.

### Anti-patterns

- ❌ Passer en stage Proposition avant signature NDA — risque juridique réel
- ❌ Identifier 1 seul décideur en B2B industriel cycle long (statistiquement faux, sauf très petit ticket)
- ❌ Ne pas documenter `risques_majeurs` — surprise en stage Négociation
- ❌ Sous-estimer la complexité technique → chiffrage faux → renégociation en stage 6

### Exemple FR

**Cabinet d'architecte intérieur Paris-Ouest** (mid-market 200 personnes, spécialisé hôtellerie). NDA signé en stage 4 car projet de refonte d'application interne propriétaire. 5 décideurs identifiés (DG, DAF, DSI, DRH, responsable maintenance). Cadrage technique livré : 3 sprints, 280 k€. Passage en proposition.

---

## Stage 5 — Proposition envoyée

### Critère d'entrée objectif

Devis chiffré + offre technique envoyés au prospect par email tracé (ou via portail appel d'offres).

### Properties à renseigner

- `date_envoi_proposition`
- `montant_propose_k_euros`
- `delai_reponse_attendu` (date)
- `lien_proposition` (lien doc partagé)

### Critère de sortie vers Stage 6

Retour du prospect reçu (questions, négociation, validation conditionnelle).

### Durée typique

2 à 4 semaines (délai prospect pour étudier la proposition).

### Anti-patterns

- ❌ Renvoyer un nouveau devis sans avoir d'abord obtenu un retour clair sur le précédent (signal de désespoir, dégrade la position)
- ❌ Ne pas tracker `date_envoi_proposition` (impossible de mesurer le délai réponse moyen)

---

## Stage 6 — Négociation

### Critère d'entrée objectif

Le prospect a reçu la proposition et est entré en phase de décision interne (tour de table, validation finale).

### Properties à renseigner

- `objections_recues` (texte libre, multi-lignes — chacune avec status traité/non traité)
- `concession_accordee_k_euros` (si applicable)
- `date_decision_attendue`

### Critère de sortie vers Stage 7

Décision finale du prospect : signature commande / contrat OU refus formel avec raison.

### Durée typique

2 à 8 semaines (très variable selon la taille du deal et le secteur).

### Anti-patterns

- ❌ Accorder des concessions sans contrepartie (perte marge structurelle, signal de faiblesse)
- ❌ Laisser un deal stagner en stage Négociation > 8 semaines sans relance structurée — c'est un Closed Lost déguisé
- ❌ Ne pas relancer car "on ne veut pas paraître insistant" (vs relancer avec un nouvel angle métier — bonne pratique)

---

## Stage 7 — Closed Won / Closed Lost

### Closed Won

**Critère d'entrée** : signature de commande / devis / contrat reçue. Daté.

**Properties** :
- `date_signature`
- `montant_final_k_euros`
- `delai_realisation_estime`
- `commercial_responsable`
- `client_satisfait` (à renseigner 3 mois après signature)

**Workflow déclenché** : onboarding client.

### Closed Lost

**Critère d'entrée** : refus formel reçu OU silence > 8 semaines après dernière relance.

**Properties OBLIGATOIRES** :
- `raison_perte` (prix / timing / concurrent / no_decision / autre — listing contraint)
- `concurrent_gagnant` (si raison = concurrent)
- `feedback_prospect` (texte libre — pourquoi cette décision)
- `recontact_possible_dans_mois` (3 / 6 / 12 / jamais)

### Anti-patterns

- ❌ Closer en Won sans signature confirmée (forecast pollué)
- ❌ Closer en Lost sans documenter la raison (perte d'apprentissage)
- ❌ Ne pas activer le workflow de recontact (perte des opportunités futures sur ce prospect)

---

## Adaptations possibles

### Pipeline court (services techniques mid-market < 50 k€)

Réduire à **5 stages** :
- MQL → SQL → Diagnostic → Proposition → Closed Won/Lost

Saute le stage Cadrage (besoin clarifié dans le diagnostic) et le stage Négociation séparé (intégré à Proposition).

### Pipeline long avec appel d'offres formel (marchés publics, défense)

Étendre à **8-9 stages** :
- MQL → SQL → Diagnostic → Cadrage → Réponse AO → Short-list → Auditions → Négociation finale → Closed

Le passage "Short-list" est crucial : c'est le premier signal objectif que vous êtes encore en course.

### Pipeline récurrent (renouvellements / upsell client existant)

Pipeline **distinct** du pipeline new business (3 stages : Identification opportunité → Proposition → Closed). Ne pas mélanger les deux — ça pourrit le forecast.

---

**Source méthode** : compilation Kōeki 2026 (inspiration méthodologique Tom Granot pour le pattern audit/plan/execute, retours terrain CCI formations + Structa Industries + missions B2B industriel FR 2024-2025). Aucun contenu copié.
