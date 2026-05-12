# Playbook — Lancer ta première campagne depuis HubSpot

**Pour qui** : commerciaux et marketeurs B2B qui ont fini le setup HubSpot (cf. playbook-setup-crm-outreach) et qui veulent maintenant lancer leur première vraie campagne depuis HubSpot, en sachant quel type de campagne choisir et comment ne pas brûler leur CRM dès la première semaine.

**Pré-requis** :
- Le playbook setup-crm-outreach a été fait (CRM nettoyé, properties créées, pipeline propre, workflows minimaux en place)
- Claude.ai avec MCP HubSpot activé
- Un Project "Cold Reach" avec ce playbook + la skill `b2b-cold-copy-psy` uploadés
- Si tu utilises aussi Lemlist en cold pur, le MCP Lemlist en parallèle
- 1-2 templates email validés en interne (au moins le squelette)

**Durée totale** : 2-3 heures réparties sur la semaine (cadrage J1, création J2, test J3, lancement J4).

**Principe non-négociable** : DIAGNOSTIC AVANT ACTION. HubSpot peut envoyer beaucoup d'emails très vite. Une campagne mal calibrée = blacklist de ton domaine en 48h. Validation humaine systématique avant le moindre envoi de masse.

---

## Phase 0 — Choisir le bon type de campagne (15 min)

**Objectif** : ne pas confondre "campagne marketing" (one-to-many vers warm leads), "séquence sales" (one-to-one outbound) et "workflow nurturing" (automation déclenchée par signal). HubSpot fait les 3, mais chaque type a sa logique, son volume, sa délivrabilité et son risque.

### Prompt 0.1 — Diagnostic du bon outil HubSpot pour ton cas

```
Via MCP HubSpot, en lecture seule, fais-moi un diagnostic pour choisir
le bon outil HubSpot pour ma première campagne.

Contexte que je vais te donner :
- Mon objectif business pour cette campagne (RDV qualifiés / inscriptions
  événement / leads nurturing / réengagement clients dormants / autre)
- Mon audience cible (nombre approximatif, niveau hiérarchique, statut
  actuel dans le funnel — cold, warm, MQL, SQL, customer)
- Mon canal principal d'acquisition aujourd'hui (cold via Lemlist /
  inbound SEO / référence / salon / autre)

Sur la base de ces 3 infos, tu me recommandes UN seul outil HubSpot
parmi ces 3 :

1. **HubSpot Marketing Email** (Marketing Hub) :
   - Pour campagnes one-to-many vers contacts opt-in
   - Bon pour : newsletter, lancement produit, événement, nurturing
   - Mauvais pour : cold outbound (pas d'opt-in préalable)
   - Risque : si tu envoies à des contacts non opt-in, tu casses la
     délivrabilité de tout ton portail

2. **HubSpot Sequences** (Sales Hub) :
   - Pour outbound one-to-one calibré, envoyé depuis l'inbox personnelle
     du sales rep (Gmail/Outlook)
   - Bon pour : follow-up post-Lemlist reply, post-démo, post-RDV
   - Mauvais pour : volume > 100 leads par rep (limite des inbox)
   - Risque : aucun problème de délivrabilité corporate, mais limité
     en volume

3. **HubSpot Workflows** (Marketing Hub ou Operations Hub) :
   - Pour automation déclenchée par un signal (form rempli, page vue,
     lead score atteint, etc.)
   - Bon pour : nurturing automatisé, qualification auto, alertes sales
   - Mauvais pour : campagnes ponctuelles (workflow = système permanent)
   - Risque : faible si bien calibré, élevé si tu ne testes pas
     le déclenchement avant activation

Donne-moi UN outil recommandé + 2 phrases de justification + le risque
principal à anticiper. Pas de fausse complétude — tu choisis, je peux
challenger.
```

**Ce que tu attends en sortie** : une recommandation tranchée parmi les 3 outils, avec justification. Pas un "ça dépend".

### Prompt 0.2 — Vérification que ton compte HubSpot a bien l'outil recommandé

```
Via MCP HubSpot, vérifie que mon compte a bien accès à l'outil recommandé
en Phase 0.1 :

- Si Marketing Email : ai-je un Marketing Hub Starter/Pro/Enterprise actif ?
  Mon domaine d'envoi est-il vérifié (DNS configuré) ?

- Si Sequences : ai-je un Sales Hub Pro/Enterprise actif ?
  Mon inbox personnelle est-elle connectée (Gmail ou Outlook OAuth) ?

- Si Workflows : ai-je un Marketing ou Operations Hub Pro/Enterprise actif ?
  Y a-t-il déjà des workflows actifs (et si oui, lesquels — risque de
  conflit avec le nouveau workflow) ?

Si l'outil n'est pas dispo dans mon compte actuel, ALERTE et propose un
plan B (par exemple : "ton plan Starter ne couvre pas les Sequences,
mais tu peux faire un envoi manuel one-to-one avec template + tracking
ouverture/clic — voici comment").

Je décide ensuite si je upgrade le plan ou j'adapte ma stratégie.
```

**Pourquoi c'est important** : se rendre compte à J+3 qu'on n'a pas le bon plan HubSpot = perdre 3 jours et toute son énergie. Vérifier à J0.

---

## Phase 1 — Cadrage de la campagne (30 min)

**Objectif** : avant de créer la moindre liste ou le moindre template, savoir exactement ce qu'on cherche à provoquer chez le destinataire.

### Prompt 1.1 — Définir l'objectif de la campagne en 1 phrase

```
Aide-moi à formaliser l'objectif de cette campagne en UNE phrase
actionnable et mesurable, en mode socratique (pose-moi 4-5 questions
avant de proposer une formulation).

Tes questions doivent toucher :
1. Quel comportement précis je veux que le destinataire fasse à la fin
   de cette campagne ? (cliquer un lien / prendre RDV / répondre à mon
   mail / s'inscrire à un événement / acheter / autre)
2. Quel est mon volume cible (nombre de destinataires) ?
3. Quel est mon taux de conversion attendu et est-il réaliste pour
   mon secteur et ce type de campagne ?
4. Quelle est ma deadline (envoi du dernier email de la séquence) ?
5. Quel est mon critère d'arrêt en cas de signaux négatifs (bounce
   rate, spam complaint, désabonnement) ?

Sur la base de mes réponses, propose-moi une phrase d'objectif type :
"Provoquer X auprès de Y contacts d'ici Z, avec un taux de conversion
cible de W%, et un critère d'arrêt si V."
```

**Ce que tu attends en sortie** : une phrase d'objectif que tu peux relire dans 3 semaines et savoir exactement où on en est.

### Prompt 1.2 — Vérifier l'opt-in et la base légale d'envoi

```
Via MCP HubSpot, audite l'audience cible que je vais envoyer (sur la base
des critères que je vais te donner ou du Smart List existant) selon
ces critères RGPD :

1. Combien de contacts ont un opt-in marketing explicite documenté
   (case cochée, date, source) ?
2. Combien sont des contacts B2B avec adresse pro nominative
   (intérêt légitime opposable) ?
3. Combien sont déjà clients ou anciens clients (relation contractuelle
   préexistante) ?
4. Combien n'ont aucune base légale claire pour cet envoi ?

Pour chaque catégorie, recommande :
- OK pour cette campagne (et sous quelle base légale)
- À exclure de la campagne (sans opt-in valide)
- Cas limite à arbitrer manuellement

Termine par un volume final autorisé pour la campagne.
```

**Pourquoi c'est important** : un envoi à des contacts sans base légale = spam complaint quasi-certain + amende RGPD potentielle. Vérifier avant, pas après.

### Prompt 1.3 — Calibrage hiérarchique de la copy

```
J'invoque la skill b2b-cold-copy-psy.

Sur l'audience qu'on vient de valider (Phase 1.2), donne-moi la
répartition par niveau hiérarchique :
- VP/C-level (DG, DGA, directeurs)
- Manager-level (Head of, Director, Lead)
- IC (Individual Contributors)

Pour chaque niveau présent dans mon audience, calibre la copy attendue
(longueur, ton, vouvoiement, angle, CTA) selon les patterns de la skill.

Si la répartition est trop déséquilibrée (genre 95% IC + 5% VP), recommande :
- Cibler UN seul niveau pour cette campagne (et garder les autres pour
  une vague séparée)
- OU envoyer 2 versions calibrées différemment (split par segment)

Je décide ensuite si on split ou on ne cible qu'un niveau.
```

**Pourquoi c'est important** : envoyer le même email à un DG et à un sales rep = perdre les deux. La skill `b2b-cold-copy-psy` fait ce calibrage pour toi, autant l'utiliser dès maintenant.

---

## Phase 2 — Création de la liste cible (30 min)

**Objectif** : matérialiser dans HubSpot la liste qui va recevoir la campagne, avec les bons filtres et un volume validé.

### Prompt 2.1 — Création de la Smart List (ou Static List) cible

```
Via MCP HubSpot, crée la liste cible pour ma campagne. Avant de la créer,
montre-moi :

1. Si tu recommandes Smart List (dynamique, auto-updating) ou Static List
   (figée au moment de la création) — et pourquoi pour ce cas précis
2. Les critères de filtres exacts (en logique HubSpot)
3. Le volume estimé que retournera la liste
4. Si certains contacts seraient inclus par erreur (genre customers
   actifs qui ne devraient pas recevoir une campagne de prospection)

Je valide la structure avant que tu crées la liste.

Nom proposé pour la liste : "Cible-{nom-campagne}-{YYYY-MM-DD}".
```

**Pourquoi c'est important** : une liste mal nommée à 50 listes = recherche impossible dans 6 mois. Une nomenclature dès le début sauve.

### Prompt 2.2 — Exclusions explicites

```
Via MCP HubSpot, sur la liste cible créée en 2.1, applique ces 5
exclusions obligatoires :

1. Tous les contacts unsubscribed_from_all_email = true
2. Tous les contacts marqués comme hard_bounced
3. Tous les contacts Customer actifs (sauf si l'objectif explicite est
   du nurturing customer)
4. Tous les contacts déjà dans une campagne active (cross-campagne hygiène)
5. Tous les contacts sans propriété "Source du lead" renseignée (suspicion
   de mauvaise qualité de données)

Donne-moi le volume final après exclusions et la décomposition par
exclusion (combien de contacts retirés à cause de quel critère).

Si le volume final est < 50% du volume initial, ALERTE — il y a un
problème de qualité de base. Diagnostic recommandé avant lancement.
```

**Pourquoi c'est important** : envoyer à un unsubscribed = spam complaint. À un Customer actif en mode prospection = expérience client cassée. À un contact déjà dans 2 campagnes = harcèlement.

---

## Phase 3 — Préparation des templates email (45 min)

**Objectif** : produire les 3-5 emails de la séquence, calibrés sur la voix Kōeki et le niveau hiérarchique cible.

### Prompt 3.1 — Production de la séquence email

```
J'invoque la skill b2b-cold-copy-psy en mode standard (séquence 4 emails).

Contexte :
- Audience : [calibrage validé en Phase 1.3]
- Outil HubSpot : [outil choisi en Phase 0.1]
- Objectif business : [phrase formalisée en Phase 1.1]
- Signal d'intent disponible : oui/non, et lequel

Produis la séquence complète :
- Email 1 (J0) : accroche [framework recommandé par la skill]
- Email 2 (J+3-4) : preuve concrète, nouvel angle
- Email 3 (J+7-10) : valeur additionnelle
- Email 4 (J+14-21) : break-up éthique

Pour chaque email :
- Sujet (3 variantes A/B/C)
- Corps avec longueur calibrée hiérarchique
- CTA adapté
- Variables HubSpot à insérer (genre {contact.firstname}, {company.name},
  ou propriétés custom)
- Anti-patterns évités (voix Kōeki + RGPD + frontière éthique)
```

### Prompt 3.2 — Upload des templates dans HubSpot

```
Via MCP HubSpot, crée les 4 templates email dans HubSpot avec :

- Nom : "{campagne}-Email{N}-{angle}" (ex : "Q2-OF-Tech-HOT-Email1-Signal")
- Catégorie : Sales (si Sequence) ou Marketing (si Marketing Email)
- Subject lines : les 3 variantes (à A/B tester)
- Body : version validée
- Tracking : opens + clicks activés (sans excès — 1 lien max)

Avant création effective, récap des 4 templates pour validation finale.
Je valide template par template.
```

**Pourquoi c'est important** : un template mal nommé à 200 templates = perdu à jamais. Convention dès le début.

### Prompt 3.3 — Tokens de personnalisation et fallback

```
Via MCP HubSpot, pour chaque template, vérifie que les tokens de
personnalisation ont un fallback configuré.

Exemple : si tu utilises {contact.firstname}, et que ce champ est vide
chez certains contacts, sans fallback HubSpot va envoyer "Bonjour ,"
ou pire "Bonjour [Contact First Name]," — désastreux.

Pour chaque token utilisé :
- Pourcentage de la liste cible qui a cette propriété remplie
- Fallback recommandé si vide (ex : "Bonjour" tout court, ou prénom
  par défaut comme "vous", ou exclusion du contact)
- Action corrective si le fallback est lui-même cassé

Donne-moi un tableau : token / taux de remplissage / fallback /
recommandation.
```

**Pourquoi c'est important** : un email envoyé avec "Bonjour [First Name]" en texte brut = signal "spam" immédiat pour le destinataire. Désastre garanti.

---

## Phase 4 — Construction de la séquence / workflow (45 min)

**Objectif** : matérialiser dans HubSpot la mécanique d'envoi (séquence Sales, ou Marketing Email automation, ou Workflow).

### Prompt 4.1 — Construction selon l'outil choisi en Phase 0

```
Via MCP HubSpot, construis la mécanique d'envoi selon l'outil
recommandé en Phase 0.1 :

Si Marketing Email :
- Crée une "Email Campaign" avec les 4 emails de la séquence
- Configure les délais (J0, J+3-4, J+7-10, J+14-21)
- Active : tracking ouvertures, clics, stop-on-reply (si dispo)
- Configure les conditions de continuation (envoyer email 2 seulement
  si email 1 a été ouvert ? Sinon envoi à tous ?)

Si Sequences :
- Crée une "Sequence" avec les 4 steps
- Stop-on-reply activé (par défaut)
- Personalization tokens validés
- Volume max par jour par sales rep (recommandation : 30-50/jour
  selon maturité de l'inbox)

Si Workflow :
- Crée le "Workflow" avec le trigger défini en Phase 1.1
- Configure les conditions de branching (si X comportement → email A,
  sinon email B)
- Activate les delays appropriés
- Configure les actions de sortie (deal créé, contact tagué, owner
  notifié, etc.)

Avant l'activation effective, montre-moi la structure complète et
demande validation pour CHAQUE step.
```

### Prompt 4.2 — Configuration des conditions d'arrêt

```
Via MCP HubSpot, sur la mécanique construite en 4.1, configure les
conditions d'arrêt :

1. Stop si le contact répond à un email de la séquence
2. Stop si le contact clique sur "désinscription"
3. Stop si le contact passe en stage "Customer" pendant la séquence
4. Stop si le contact passe en stage "Closed Lost" (deal perdu)
5. Stop si le contact n'ouvre AUCUN email après 3 envois (signal de
   non-intérêt — éviter le harcèlement)

Pour chaque condition, vérifie qu'elle est correctement implémentée
dans HubSpot (sequence settings ou workflow logic).

Si une condition n'est pas implémentable nativement (par exemple,
Marketing Email ne fait pas stop-on-reply automatique), propose
un work-around manuel ou un workflow complémentaire.
```

**Pourquoi c'est important** : un contact qui te répond et reçoit la suite de la séquence = brûlage de relation + crédibilité ruinée.

---

## Phase 5 — Test puis lancement progressif (30 min)

**Objectif** : ne PAS lancer à 500 contacts d'un coup. Test sur petit échantillon, validation, escalade progressive.

### Prompt 5.1 — Test sur échantillon contrôlé

```
Via MCP HubSpot, avant le lancement de masse, fais le test sur un
sous-ensemble de 5-10 contacts contrôlés :

- 3 contacts internes (toi, Diana, un test mail interne)
- 5-7 contacts réels représentatifs des différents archétypes
  de la liste cible (1 VP, 2 managers, 2 IC, etc.)

Configure cette campagne de TEST séparée (nom : "TEST-{campagne}-{date}")
et lance-la.

Attends 48h, puis fais-moi un rapport :
- Tous les emails sont-ils arrivés en boîte de réception (pas spam) ?
- Le rendu mobile est-il correct ?
- Les tokens de personnalisation se remplissent-ils bien ?
- Y a-t-il des bounces ou erreurs techniques ?
- Les contacts réels ont-ils eu des retours (que tu auras croisés
  manuellement dans l'inbox) ?

Si tout est OK : GO pour lancement de masse (Phase 5.2).
Si problème : diagnostic + correction avant Phase 5.2.
```

**Pourquoi c'est important** : un bug sur la personnalisation, c'est mieux de le découvrir sur 7 contacts que sur 500.

### Prompt 5.2 — Lancement progressif (par lots)

```
Via MCP HubSpot, après validation du test, lance la campagne en mode
PROGRESSIF :

Jour 1 (J0) :
- Envoi à 20% de la liste cible (volume max)
- Monitoring intensif : bounce rate, spam complaints, replies

Jour 2 (J+1) :
- Check J+1 : si tous les indicateurs sont verts (bounce <3%, complaint
  <0.1%, pas d'alerte délivrabilité), passer au lot suivant

Jour 3 (J+2) :
- Envoi à 30% supplémentaires (cumul 50%)

Jour 5 (J+4) :
- Envoi des 50% restants

À tout moment, si un indicateur passe en zone rouge, STOP la campagne
et fais-moi un diagnostic. Aucune escalade automatique.
```

**Pourquoi c'est important** : envoyer 500 emails en 1 jour depuis une mailbox qui en envoie 30/jour normalement = signal anormal pour Gmail/Outlook = blacklist en 24h. Le progressif sauve.

---

## Phase 6 — Monitoring et itération (continu)

### Prompt 6.1 — Check J+2 du lancement de masse

```
Via MCP HubSpot, fais le check J+2 de la campagne "{nom-campagne}" :

1. Volume envoyé jusqu'à présent
2. Open rate (seuil OK : >35% en B2B 2026)
3. Click rate (si lien dans email, seuil OK : >5%)
4. Reply rate (seuil OK : >2% en B2B cold, >5% en B2B warm)
5. Bounce rate (seuil rouge : >3%)
6. Unsubscribe rate (seuil rouge : >1%)
7. Spam complaints (seuil rouge : >0.05%)

Pour chaque indicateur en zone rouge, hypothèse + action corrective.
Je valide les actions avant exécution.

Si tout est sain : GO continuation. Sinon : pause + diagnostic.
```

### Prompt 6.2 — Itération à J+7 sur l'email 2

```
Via MCP HubSpot, sur la base des résultats de l'email 1, ajuste
l'email 2 (qui n'est pas encore parti) :

1. Le sujet de l'email 1 qui a le meilleur open rate (parmi les 3
   variantes A/B/C) — réutilise sa formule pour l'email 2
2. Les contacts qui ont CLIQUÉ sur l'email 1 (signal d'intent fort)
   doivent recevoir un email 2 plus avancé (RDV proposé directement)
3. Les contacts qui ont SEULEMENT OUVERT mais pas cliqué reçoivent
   l'email 2 standard (preuve concrète, soft CTA)
4. Les contacts qui n'ont PAS OUVERT reçoivent un email 2 avec un
   sujet complètement différent (changement d'angle)

Cette segmentation à mi-parcours triple le reply rate en moyenne.
Validation par moi avant application.
```

**Pourquoi c'est important** : sans cette segmentation à mi-parcours, tu envoies les 4 emails à tout le monde indifférement. La data du comportement email 1 est de l'or, exploite-la.

### Prompt 6.3 — Bilan post-campagne (J+30 après lancement)

```
Via MCP HubSpot, fais-moi le bilan complet de la campagne
"{nom-campagne}" à J+30 :

1. Métriques finales (open / click / reply / bounce / unsubscribe /
   complaint, en valeurs absolues ET en pourcentage)
2. Conversion vers l'objectif business défini en Phase 1.1
3. Coût estimé de la campagne (temps Sébastien + temps Diana +
   coût HubSpot + coût des outils de sourcing si utilisés)
4. ROI estimé (revenus générés / coût)
5. Top 3 emails qui ont marché et top 3 qui ont flopé (par taux
   de réponse)
6. Apprentissages pour la prochaine campagne (à noter dans une note
   HubSpot ou ailleurs)

Termine par : "Trois leçons à retenir pour la prochaine campagne,
par ordre d'impact."
```

**Pourquoi c'est important** : sans bilan, tu refais la même campagne dans 3 mois avec les mêmes erreurs. Le bilan transforme l'expérience en compétence.

---

## Anti-patterns à éviter pendant le lancement

- ❌ Lancer à toute la liste le même jour (saturation mailbox + signal anormal)
- ❌ Utiliser Marketing Email pour du cold pur (pas d'opt-in = casse délivrabilité corporate)
- ❌ Configurer la séquence sans stop-on-reply activé
- ❌ Tokens de personnalisation sans fallback (rendu "Bonjour [First Name]" garanti)
- ❌ Tester sur 0 contact "réel" avant le lancement de masse
- ❌ Ignorer un bounce rate qui monte au-dessus de 3% (= problème majeur de sourcing)
- ❌ Ne pas segmenter l'email 2 selon le comportement email 1
- ❌ Lancer une nouvelle campagne pendant qu'une autre tourne sur la même mailbox sans calcul de volume cumulé
- ❌ Ignorer les Customer actifs dans la liste cible (= expérience client cassée)
- ❌ Sauter le bilan post-campagne (J+30) → perdre l'apprentissage

---

## Comment utiliser ce playbook en pratique

1. Le playbook s'inscrit APRÈS le setup HubSpot (cf. playbook-setup-crm-outreach)
2. Copier-colle UN prompt à la fois dans Claude.ai (Project Cold Reach avec MCP HubSpot connecté)
3. VALIDE explicitement avant toute création (template, liste, sequence, workflow)
4. Garde une trace dans une note HubSpot de chaque décision majeure prise
5. N'enchaîne pas toutes les phases d'une traite — fais une pause entre Phase 3 et Phase 5

---

## Si tu n'as que 30 minutes au démarrage

Fais Phase 0 + Phase 1.1 + Phase 1.2. Tu sors avec :
- L'outil HubSpot bon pour ton cas validé
- L'objectif de campagne formalisé en 1 phrase
- L'audience cible validée RGPD

C'est le minimum pour ne pas partir dans une mauvaise direction. Le reste peut attendre la semaine suivante.

---

## Complémentarité avec les autres playbooks

| Avant | Pendant | Après |
|---|---|---|
| playbook-setup-crm-outreach (CRM prêt) | playbook-launch-first-campaign HubSpot (cette campagne) | playbook-weekly-pipeline-review (suivi des deals générés) |
| Skill b2b-cold-copy-psy invoquée Phase 1.3 et 3.1 | playbook-launch-first-campaign Lemlist (si campagne en parallèle pure cold via Lemlist) | playbook-reporting-monthly (analyse mensuelle) |

Ce playbook s'enchaîne particulièrement bien avec :
- **playbook-setup-crm-outreach** (avant) : sans setup CRM propre, cette campagne va planter
- **playbook-launch-first-campaign Lemlist** (en parallèle) : si tu veux séparer le cold pur (Lemlist) du nurturing/post-reply (HubSpot)
- **playbook-weekly-pipeline-review** (après) : pour suivre les deals que cette campagne aura générés