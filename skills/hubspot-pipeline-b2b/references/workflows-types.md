# Workflows HubSpot types pour B2B industriel FR

> Référence chargée à la demande par la skill `hubspot-pipeline-b2b`. Workflows HubSpot recommandés pour le pipeline B2B industriel francophone : nurturing, notifications, rappels, reporting.

---

## Sommaire

- [Principe général des workflows en B2B industriel](#principe)
- [Workflow 1 — Nurturing MQL → SQL](#nurturing)
- [Workflow 2 — Notification équipe technique sur passage Diagnostic](#notif-technique)
- [Workflow 3 — Création de tâches commerciales par stage](#taches)
- [Workflow 4 — Rappel deal dormant > 14 jours](#dormant)
- [Workflow 5 — Reporting hebdo pipeline](#reporting)
- [Workflow 6 — Recontact Closed Lost à la bonne fenêtre](#recontact)
- [Anti-patterns workflows](#anti-patterns)

---

## Principe général des workflows en B2B industriel

Les workflows HubSpot automatisent des actions répétitives. En B2B industriel français (cycle long, multi-décideurs), ils servent principalement à :

1. **Maintenir la cadence** sur des cycles longs (rappels)
2. **Synchroniser les équipes** (sales + technique + qualité)
3. **Éviter les pertes par oubli** (deals dormants)
4. **Tracer les passages de stage** (validation humaine systématique avant automatisation)

⚠️ **Garde-fou universel** : aucun workflow n'envoie d'email externe ou ne change un statut deal SANS validation humaine — sauf le nurturing MQL clairement consenti par le prospect. Les autres workflows déclenchent des notifications internes ou créent des tâches, jamais des actions externes irréversibles.

---

## Workflow 1 — Nurturing MQL → SQL

### Déclencheur

Un `contact` passe en stage `MQL` ET `consentement_marketing = true`.

### Actions

1. **Jour 0** : envoi d'un email de bienvenue + contenu sectoriel pertinent (selon `code_NAF` ou `secteur_principal`)
2. **Jour +3** : si pas d'ouverture, deuxième email avec angle différent
3. **Jour +7** : si pas d'interaction depuis 7 jours, créer une tâche pour le sales : "Qualifier ce MQL"
4. **Jour +14** : si pas qualifié à J+14, ajouter le contact à une liste "MQL à requalifier le mois prochain"

### Properties impactées

- `mql_to_sql_conversion_date` (mise à jour si conversion)
- `last_nurturing_interaction` (chaque ouverture / clic)

### Validation humaine

Le passage MQL → SQL reste manuel (Sales). Le workflow déclenche les invitations à qualifier, pas la qualification elle-même.

### Cas FR — exemple

**Mécanique Précision Toulouse** capture un MQL via formulaire sur leur page "Recrutement soudeurs". Le workflow envoie J0 un livre blanc "Formation soudeurs certifiés EN ISO 9606-1 — 5 patterns qui marchent". Le prospect télécharge → tâche créée pour le sales : qualifier.

---

## Workflow 2 — Notification équipe technique sur passage Diagnostic

### Déclencheur

Un `deal` passe en stage `Diagnostic technique`.

### Actions

1. **Notification interne** (Slack ou email) au responsable technique mentionné comme `owner` du deal ou à un groupe `equipe_technique`
2. **Création d'une tâche** : "RDV technique à programmer dans les 7 jours"
3. **Vérification automatique** : si `statut_NDA = À demander` ou `À envoyer`, créer aussi une tâche "Envoyer NDA"
4. **Email automatique au prospect** (avec template validé) : confirmation du passage en phase Diagnostic + invitation à programmer la visite

### Properties impactées

- `date_rdv_technique` (à renseigner manuellement après programmation)

### Validation humaine

L'email au prospect utilise un template validé. Le responsable technique reçoit la notification mais reste seul juge de la suite.

---

## Workflow 3 — Création de tâches commerciales par stage

### Déclencheur

Un `deal` change de stage.

### Actions

Selon le stage atteint, créer des tâches automatiquement pour le commercial :

| Stage atteint | Tâches créées |
|---|---|
| **SQL** | "Qualifier BANT/MEDDIC en RDV" |
| **Diagnostic** | "Programmer RDV technique" + "Envoyer NDA si applicable" |
| **Cadrage** | "Finaliser plan technique" + "Identifier le buying committee complet" |
| **Proposition** | "Envoyer devis" + "Confirmer date de retour attendue" |
| **Négociation** | "Suivi hebdomadaire jusqu'à décision" |
| **Closed Won** | "Activer onboarding" + "Demander cas client si autorisé" |
| **Closed Lost** | "Documenter raison" + "Planifier recontact selon fenêtre" |

### Properties impactées

Aucune directement, mais alimente la liste de tâches du commercial.

---

## Workflow 4 — Rappel deal dormant > 14 jours

### Déclencheur

Un `deal` n'a eu **aucune activité enregistrée** (email, appel, note, changement de property) depuis 14 jours, ET son `dealstage` n'est pas Closed Won/Lost.

### Actions

1. **Notification au commercial** (`hubspot_owner`) : "Ce deal dort depuis 14 jours. À relancer ou à statuer."
2. **Création d'une tâche** : "Relance deal dormant"
3. **Si toujours dormant après 28 jours** : escalade au manager
4. **Si toujours dormant après 60 jours** : flag automatique `risques_majeurs = "Deal dormant > 60 jours, à statuer"` et tâche d'évaluation Closed Lost

### Properties impactées

- `derniere_activite_date` (mise à jour automatique)
- `risques_majeurs` (alimenté automatiquement après 60 jours)

### Validation humaine

L'éventuel passage en Closed Lost reste manuel. Le workflow alerte mais ne change pas le stage.

---

## Workflow 5 — Reporting hebdo pipeline

### Déclencheur

Tous les lundis à 8 h.

### Actions

1. **Génération automatique** d'un email récap au commercial / au manager / à l'équipe :
   - Nombre de deals par stage
   - Montant total pipeline par stage
   - Deals entrés / sortis sur la semaine
   - Deals stagnants > 14 jours
   - Forecast S+4 (4 semaines)
2. **Envoi du récap** via email HTML formaté

### Properties impactées

Aucune — c'est de la lecture.

### Cas FR

Pour une équipe sales de 3 commerciaux + 1 manager dans une PME mécanique : le récap atterrit le lundi 8h, base de la revue pipeline du mardi matin (15 min de prep au lieu de 1 heure).

---

## Workflow 6 — Recontact Closed Lost à la bonne fenêtre

### Déclencheur

Un `deal` est en `Closed Lost` ET `recontact_possible_dans_mois ≠ "Jamais"` ET la date du closing + le délai est arrivée.

### Actions

1. **Création d'une tâche** au commercial : "Recontacter ce prospect — il y a X mois, on a perdu sur [raison]. Tester si la situation a changé."
2. **Ne PAS** envoyer d'email automatique (le sales décide du timing et du contenu).
3. **Si recontacté avec succès** (nouveau deal créé), tracer la conversion Closed Lost → Won.

### Properties impactées

- `date_dernier_recontact` (lors du recontact)

### Pourquoi c'est crucial en B2B industriel

Un prospect perdu sur "timing" (50 % des Closed Lost) revient souvent quand la fenêtre est bonne — à condition qu'on le rappelle au bon moment, pas trop tôt (gêne) ni trop tard (oubli ou concurrent en place).

---

## Anti-patterns workflows

- ❌ **Workflow qui envoie un email externe sans validation humaine** sur un deal en cours de négociation (risque énorme — message inadapté qui flingue le deal)
- ❌ **Workflow qui change automatiquement le `dealstage`** sans intervention humaine (perte du contrôle, risque de fausser le forecast)
- ❌ **Workflow trop bavard** qui notifie le commercial 15 fois par jour → désactivation par fatigue, perte de l'outil
- ❌ **Workflow sans condition d'arrêt** (envoie un email tous les 3 jours pendant 6 mois)
- ❌ **Workflow qui s'exécute en parallèle d'un autre** sur le même deal avec actions contradictoires
- ❌ **Workflow non documenté** dans HubSpot (autres collègues ne savent pas qu'il existe → confusion en cas de bug)
- ❌ **Workflow qui dépend d'une property libre** au lieu d'un dropdown (la moindre typo casse le déclencheur)

---

## Comment les implémenter dans HubSpot

Doc HubSpot officielle : [developers.hubspot.com](https://developers.hubspot.com) (section Workflows API).

Méthodes :
1. **Via UI HubSpot** : Settings → Workflows → Create workflow. Recommandé pour débuter.
2. **Via MCP HubSpot** : appel `workflows` API pour les créer programmatiquement (si vous voulez les versionner dans git).
3. **Validation systématique** : tester chaque workflow sur un deal de test AVANT activation sur les vrais deals.

---

**Source méthode** : compilation Kōeki 2026 (workflows HubSpot adaptés au B2B industriel FR + retours terrain CCI formations + missions de structuration CRM 2024-2025). Aucun contenu copié de sources tierces.
