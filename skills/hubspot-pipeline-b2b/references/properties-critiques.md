# Properties HubSpot critiques pour B2B industriel FR

> Référence chargée à la demande par la skill `hubspot-pipeline-b2b`. Liste des properties HubSpot à créer en plus des standards, pour servir le B2B industriel francophone.

---

## Sommaire

- [Pourquoi ces properties au-delà des standards](#pourquoi)
- [Properties sur l'objet `companies`](#companies)
- [Properties sur l'objet `contacts`](#contacts)
- [Properties sur l'objet `deals`](#deals)
- [Conventions de nommage et de typage](#conventions)
- [Comment les créer dans HubSpot](#creation)

---

## Pourquoi ces properties au-delà des standards

Les properties HubSpot par défaut (`amount`, `closedate`, `dealstage`, `pipeline`) sont calibrées pour le SaaS US. Le B2B industriel français nécessite de tracker explicitement :

1. **La structure de l'entreprise prospect** (taille, NAF, donneur d'ordre final si fournisseur intermédiaire)
2. **Les contraintes contractuelles** (NDA, certifications normatives, marchés publics)
3. **Le buying committee** (multi-décideurs avec rôle et sentiment)
4. **Le contexte économique** (budget, cycle, concurrents, risques)

Sans ces properties, le pipeline reste superficiel et le reporting impossible.

---

## Properties sur l'objet `companies`

### `taille_entreprise`

- **Type** : Dropdown (listing contraint)
- **Valeurs** : `TPE (< 10)`, `PME (10-249)`, `ETI (250-4999)`, `Grand compte (≥ 5000)`
- **Pourquoi** : le calibrage du pipeline change radicalement selon la taille. Aussi pertinent pour le reporting par segment.

### `code_NAF`

- **Type** : Texte (avec validation regex 4-5 chiffres + 1 lettre)
- **Valeurs** : codes APE/NAF français (ex : `2841Z`, `2932Z`, `7022Z`)
- **Pourquoi** : permet de segmenter par secteur d'activité réel français. Préférable au champ `industry` HubSpot (qui est anglo-saxon).
- **Bonus** : enrichissement automatique possible via API INSEE / Pappers.

### `donneur_ordre_final`

- **Type** : Texte libre
- **Valeurs** : nom du client final si le prospect est lui-même fournisseur intermédiaire (Tier-2, Tier-3)
- **Pourquoi** : en B2B industriel, le décideur réel peut être en aval du prospect direct (ex : Mécanique Précision Toulouse vend à Airbus via Latécoère = Tier-1).

### `certifications_qualite`

- **Type** : Multi-select
- **Valeurs** : `ISO 9001`, `EN 9100 (aéro)`, `IATF 16949 (auto)`, `ISO 13485 (médical)`, `ISO 14001 (environnement)`, `FSC (bois)`, `EN ISO 9606-1 (soudage)`, `Qualiopi (formation)`, `Autre`
- **Pourquoi** : les certifications conditionnent souvent l'accès au prospect. Sans ISO 9001, pas de référencement chez les grands donneurs d'ordres industriels.

### `secteur_principal`

- **Type** : Dropdown
- **Valeurs** : `Mécanique`, `Plasturgie`, `Électronique`, `Aérospatial`, `Automobile`, `Médical`, `Énergie`, `Construction`, `Services techniques`, `Autre`
- **Pourquoi** : segmentation rapide pour reporting + workflows ciblés.

---

## Properties sur l'objet `contacts`

### `role_dans_decision`

- **Type** : Dropdown
- **Valeurs** : `Decideur final`, `Champion interne`, `Influenceur technique`, `Acheteur opérationnel`, `Validateur (DAF / juridique / qualité)`, `Détracteur`, `Inconnu`
- **Pourquoi** : permet de mapper le buying committee côté `contacts`, et de déclencher des actions différentes selon le rôle.

### `sentiment_envers_offre`

- **Type** : Dropdown
- **Valeurs** : `Très favorable`, `Favorable`, `Neutre`, `Réservé`, `Opposé`, `Inconnu`
- **Pourquoi** : tracker le sentiment de chaque décideur permet d'anticiper les vetos.

### `derniere_interaction_date`

- **Type** : Date
- **Valeurs** : automatiquement mis à jour via workflow lors de toute interaction
- **Pourquoi** : identification des contacts qui dorment depuis trop longtemps.

---

## Properties sur l'objet `deals`

### Properties pipeline B2B industriel FR

#### `statut_NDA`

- **Type** : Dropdown
- **Valeurs** : `Non requis`, `À demander`, `Envoyé`, `Reçu signé`, `Refusé`
- **Pourquoi** : crucial pour éviter les fuites d'information sensibles. Conditionne aussi le passage à certains stages.

#### `statut_appel_offre`

- **Type** : Dropdown
- **Valeurs** : `N/A (vente directe)`, `AO public en cours`, `AO privé en cours`, `Short-listé`, `Auditionné`, `AO clos perdu`, `AO clos gagné`
- **Pourquoi** : trace dédiée pour les deals via appel d'offres (déontologie + workflow spécifique).

#### `decideurs_identifies`

- **Type** : Texte multi-ligne
- **Valeurs** : texte libre, format recommandé "Prénom Nom — Rôle — Sentiment" sur une ligne par décideur
- **Pourquoi** : vue d'ensemble du buying committee sur le deal. À tenir à jour à chaque interaction.

#### `budget_estime_k_euros`

- **Type** : Nombre
- **Valeurs** : entier (en milliers d'euros)
- **Pourquoi** : permet le filtrage et le reporting par tranches.

#### `cycle_estime_mois`

- **Type** : Nombre
- **Valeurs** : entier (en mois)
- **Pourquoi** : permet d'identifier les deals qui dépassent leur cycle prévu (signal d'alerte).

#### `source_lead`

- **Type** : Dropdown
- **Valeurs** : `LinkedIn outreach`, `Cold email Lemlist`, `Salon professionnel`, `Recommandation client`, `Site web (formulaire)`, `Appel entrant`, `Appel d'offres public`, `Référencement organique`, `Autre`
- **Pourquoi** : ROI par source de lead, indispensable pour piloter l'acquisition.

#### `concurrents_identifies`

- **Type** : Texte multi-ligne
- **Valeurs** : noms des concurrents en lice
- **Pourquoi** : permet de préparer le différenciateur et d'anticiper les arguments.

#### `risques_majeurs`

- **Type** : Texte multi-ligne
- **Valeurs** : risques identifiés sur le deal (timing, budget non confirmé, concurrence agressive, changement de décideur, etc.)
- **Pourquoi** : forecast plus honnête, anticipation des problèmes.

#### `raison_perte` (uniquement si Closed Lost)

- **Type** : Dropdown
- **Valeurs** : `Prix`, `Timing`, `Concurrent`, `No decision`, `Pas de budget`, `Changement de scope`, `Autre`
- **Pourquoi** : permet de mesurer les patterns de perte et d'orienter la stratégie.

#### `recontact_possible_dans_mois` (uniquement si Closed Lost)

- **Type** : Dropdown
- **Valeurs** : `3`, `6`, `12`, `24`, `Jamais`
- **Pourquoi** : automatiser le recontact à la bonne fenêtre.

---

## Conventions de nommage et de typage

### Nommage des properties

- **Snake_case** en français : `taille_entreprise`, `statut_NDA`, `code_NAF`
- Pas d'accent dans les noms internes (HubSpot supporte mais cause des bugs API)
- Préfixe `industriel_` si la property ne s'applique qu'au pipeline industriel (pas au pipeline SaaS / services si vous avez plusieurs pipelines)

### Typage

- **Dropdown contraint** dès que possible (évite les valeurs incohérentes)
- **Multi-select** uniquement si plusieurs valeurs simultanées possibles (certifications, par exemple)
- **Texte libre** uniquement pour les champs intrinsèquement variables (decideurs_identifies, risques_majeurs)

### Permissions

- Properties contenant des infos sous NDA : restreindre l'accès aux commerciaux du deal + admin
- Properties RGPD-sensibles : accès limité

---

## Comment les créer dans HubSpot

Doc HubSpot officielle : [developers.hubspot.com](https://developers.hubspot.com) (section CRM API / Properties).

Méthodes :
1. **Via UI HubSpot** : Settings → Properties → Create property. Lent mais didactique.
2. **Via MCP HubSpot** : appel direct à l'API `properties` en passant par le connecteur MCP officiel Anthropic. Plus rapide pour créer 20+ properties d'un coup.
3. **Via import CSV** : pour les valeurs Dropdown, pratique de pré-remplir via import.

Validation après création :
- Tester chaque property sur un deal test
- Vérifier que les valeurs Dropdown apparaissent bien
- Vérifier les permissions

---

**Source méthode** : compilation Kōeki 2026 (best practices CRM B2B industriel FR + adaptation au standard HubSpot 2026). Aucun contenu copié de sources tierces.
