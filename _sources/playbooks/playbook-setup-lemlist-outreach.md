# Playbook — Mettre Lemlist au carré avant de lancer une campagne outbound

**Pour qui** : commerciaux et marketeurs B2B qui ont un compte Lemlist mais qui ne sont pas admin technique, et qui veulent que leur compte soit prêt à recevoir et envoyer une campagne outbound sans brûler leur domaine.

**Pré-requis** : Claude.ai avec le connecteur Lemlist MCP activé (via OAuth `https://app.lemlist.com/mcp` ou API key). Un Project "Cold Reach" (ou équivalent) où ce playbook est uploadé.

**Durée totale** : environ 2 à 3 heures pour la première passe complète (à étaler sur la semaine si besoin).

**Principe non-négociable** : DIAGNOSTIC AVANT ACTION. Pour chaque étape, Claude LIT et PROPOSE. C'est toi qui VALIDES avant la moindre modification. Aucune pause/relance de campagne sans ton OK explicite. Ce playbook est pédagogique, pas une autopilote.

---

## Phase 0 — Le diagnostic général (15 min)

**Objectif** : avoir une vue d'ensemble de l'état du compte Lemlist avant de toucher à quoi que ce soit.

### Prompt 0.1 — État des lieux global

```
Fais-moi un diagnostic général de mon compte Lemlist via MCP, en lecture seule.
Ne modifie rien. Donne-moi un tableau de synthèse avec ces 8 indicateurs :

1. Nombre de mailboxes connectées (avec leur statut : actives / paused / disconnected)
2. Nombre de domaines sender utilisés (principaux + sub-domains dédiés outbound)
3. Statut Lemwarm sur chaque mailbox (actif / inactif / score de réputation)
4. Nombre de campagnes actives (running) + nombre en pause + nombre archivées
5. Volume d'envoi cumulé sur les 30 derniers jours
6. Performance moyenne 30 derniers jours : open rate, reply rate, bounce rate
7. Nombre de leads dans la blocklist / unsubscribed list (cumul)
8. Date de création du compte (pour évaluer l'ancienneté)

Pour chaque indicateur, ajoute UNE observation rapide
("c'est dans les clous", "c'est suspect", "c'est dangereux", etc.).

Termine par : "Voilà l'état des lieux. Sur ces 8 dimensions,
laquelle t'inquiète le plus en vue d'un lancement de campagne ?"
```

**Ce que tu attends en sortie** : une photo claire de ton compte Lemlist en 1 minute de lecture, avec les zones de danger identifiées.

---

## Phase 1 — Hygiène délivrabilité (45 min)

**Objectif** : t'assurer que ton infra technique d'envoi est saine, sinon tout le reste ne sert à rien. Pas de campagne tant que la délivrabilité n'est pas validée.

### Prompt 1.1 — Audit DKIM / SPF / DMARC

```
Via MCP Lemlist, liste tous les domaines sender que j'utilise pour envoyer
des cold emails. Pour chacun, vérifie l'état de configuration DNS :

1. SPF : présent et correct (Lemlist autorisé dans le SPF) ?
2. DKIM : configuré et signé par Lemlist ?
3. DMARC : présent et avec quelle politique (none / quarantine / reject) ?
4. MX : configuration cohérente ?
5. Domaine principal vs sub-domain dédié outbound : utilises-tu un sub-domain
   isolé pour le cold (ex : send.koeki.fr) ou tu envoies depuis ton domaine
   principal koeki.fr ?

Si une config n'est pas optimale, donne-moi :
- Le risque réel (réception en spam, brûlage du domaine principal, etc.)
- La correction à apporter (avec l'enregistrement DNS exact à ajouter)
- L'urgence (à faire avant lancement / dans le mois / pas critique)

Je ne touche pas au DNS sans avoir validé chaque proposition.
```

**Pourquoi c'est important** : 70% des problèmes Lemlist viennent du DNS mal configuré. Sans SPF/DKIM corrects, tes emails tombent en spam ou flaggent ton domaine principal — risque catastrophique pour l'entreprise.

### Prompt 1.2 — État de Lemwarm sur chaque mailbox

```
Via MCP Lemlist, pour chaque mailbox connectée, donne-moi :

1. Lemwarm actif (oui / non) — date d'activation
2. Volume actuel du warm-up (X emails par jour)
3. Réputation actuelle de la mailbox (score Lemlist + score externe si dispo)
4. Historique des 30 derniers jours : volumes envoyés en warm-up + en campagne réelle
5. Le ratio warm-up / campagne réelle est-il sain (recommandation Lemlist :
   warm-up représente au moins 20-30% du volume total pendant les 3 premiers mois)

Identifie les mailboxes à risque :
- Lemwarm désactivé alors que la mailbox envoie en campagne → ALERTE
- Volume de campagne >>> volume de warm-up → ALERTE
- Réputation en baisse sur 30 jours → ALERTE

Pour chaque alerte, recommande l'action corrective immédiate.
```

**Pourquoi c'est important** : Lemwarm est ton assurance vie domaine. Désactiver Lemwarm pour économiser des envois = brûler ton domaine en 2 semaines.

### Prompt 1.3 — Historique bounce et spam complaint (90 derniers jours)

```
Via MCP Lemlist, sur les 90 derniers jours :

1. Bounce rate moyen par campagne (séparer hard bounce / soft bounce)
2. Spam complaint rate (signalements "ceci est du spam")
3. Unsubscribe rate par campagne
4. Identifie les campagnes problématiques (bounce > 5% ou spam > 0.1% ou
   unsub > 5%) — ce sont des signaux d'alerte rouge

Pour chaque campagne problématique, hypothèse sur la cause :
- Liste de leads de mauvaise qualité (achetée, vieille, mal vérifiée) ?
- Copy trop agressive / pas légitime ?
- Sujet trompeur ?
- Volume trop élevé pour la maturité du domaine ?

Je décide ensuite quelles campagnes archiver et lesquelles auditer en profondeur.
```

**Pourquoi c'est important** : un compte avec historique de bounce/spam dégradé démarre toute nouvelle campagne avec un handicap. Mieux vaut purger l'historique problématique avant relance.

### Prompt 1.4 — Liste de suppression globale

```
Via MCP Lemlist, audite la liste de suppression globale :

1. Nombre total de leads en blocklist
2. Répartition par raison : unsubscribed / bounced / manually blocked /
   complaint / autre
3. Date de la dernière mise à jour majeure de la blocklist
4. Vérification cohérence : tous les unsubscribed des 90 derniers jours
   sont-ils bien dans la blocklist globale (pas juste sur la campagne d'origine) ?
5. Y a-t-il des leads dans la blocklist qui sont aussi dans une campagne
   active ? (situation impossible normalement, mais à vérifier)

Si incohérences détectées, propose-moi les actions correctives.
Ne lance aucune modification avant mon OK.
```

**Pourquoi c'est important** : un lead unsubscribed sur la campagne A qui n'est pas en blocklist globale peut recevoir la campagne B = violation RGPD + spam complaint quasi certain.

---

## Phase 2 — Hygiène des campagnes existantes (30 min)

**Objectif** : faire le ménage dans les campagnes pour éviter qu'elles parasitent ta nouvelle campagne.

### Prompt 2.1 — Identifier les campagnes zombies

```
Via MCP Lemlist, identifie les campagnes "zombies" — celles qui sont
techniquement en running mais qui :

1. N'ont reçu aucun nouveau lead depuis 30+ jours
2. N'envoient plus aucun email (séquence terminée pour tous les leads)
3. Ou consomment des slots mailbox sans produire de valeur

Pour chacune, donne-moi :
- Le nom de la campagne
- Sa date de dernière activité
- Le volume cumulé d'envois
- Sa performance (reply rate)
- Une recommandation : archiver / terminer proprement / réactiver

Je décide ensuite quelles archiver. Validation par lot autorisée.
```

**Pourquoi c'est important** : les campagnes zombies consomment des slots et brouillent le pilotage. Ne les laisse pas trainer.

### Prompt 2.2 — Leads en relance excessive

```
Via MCP Lemlist, identifie les leads qui ont été contactés sur plusieurs
campagnes différentes dans les 12 derniers mois. Spécifiquement :

1. Leads ayant reçu 2+ séquences cold sans avoir répondu une seule fois
2. Leads ayant reçu 3+ séquences cold (cas critique)
3. Leads présents dans une campagne active alors qu'ils sont déjà dans
   une autre campagne active (multi-séquence simultanée — INTERDIT)

Pour chaque catégorie, donne-moi :
- Le nombre de leads concernés
- Un échantillon de 10 (anonymisé : domaine, secteur, fonction)
- Recommandation : retrait définitif, mise en blocklist, pause sur les
  campagnes actives

Je valide la stratégie avant exécution.
```

**Pourquoi c'est important** : harceler les mêmes prospects via plusieurs séquences = certitude de spam complaint et brûlage de réputation. C'est aussi RGPD-limite.

### Prompt 2.3 — Audit cross-campagne de cohérence opt-out

```
Via MCP Lemlist, croise toutes les campagnes du compte et vérifie :

1. Un lead qui s'est désinscrit sur la campagne A est-il bien EXCLU des
   campagnes B, C, D actives ?
2. Y a-t-il des leads marqués "Bounced" sur une campagne mais encore actifs
   sur une autre ? (incohérence dangereuse)
3. Les leads avec réponse "Not interested" sur une campagne sont-ils
   exclus automatiquement des nouvelles campagnes ?

Si incohérences détectées, donne-moi :
- Le nombre exact de leads concernés
- La gravité (faible / moyenne / critique)
- L'action corrective (mise en blocklist globale recommandée pour la
  plupart des cas)

Aucun ajout en blocklist sans mon OK explicite par lot.
```

**Pourquoi c'est important** : la cohérence cross-campagne est le talon d'Achille de Lemlist. Sans audit, on harcèle des gens qui ont dit non.

---

## Phase 3 — Préparation des sources de leads (30 min)

**Objectif** : t'assurer que tes futures campagnes vont recevoir des leads propres et bien qualifiés.

### Prompt 3.1 — Audit des sources de leads connectées

```
Via MCP Lemlist, liste les sources de leads que j'utilise activement :

1. Lemlist Lead Finder (intégré)
2. Imports CSV manuels (combien dans les 90 derniers jours ?)
3. Intégrations CRM (HubSpot, Pipedrive, autres) — actives ?
4. Webhooks ou API externes (Clay, Apollo, Lead Magic, etc.)
5. LinkedIn extension Lemlist

Pour chaque source :
- Volume cumulé de leads créés sur 90 jours
- Performance moyenne des leads issus de cette source (reply rate)
- Qualité (taux de bounce, taux d'opt-out)

Identifie :
- La source la plus performante (où concentrer le sourcing)
- La source la moins performante (à arrêter ou à challenger)
- Les sources dormantes (configurées mais plus alimentées)
```

**Pourquoi c'est important** : 80% de ta performance vient de 20% de tes sources. Sans cet audit, tu continues à payer pour des outils qui te servent peu.

### Prompt 3.2 — Vérification de la qualité des emails

```
Via MCP Lemlist, sur les 500 derniers leads ajoutés au compte
(ou les 30 derniers jours, selon le volume) :

1. Pourcentage avec email professionnel (domaine != gmail/yahoo/hotmail/etc.)
2. Pourcentage avec email vérifié (statut "valid" dans Lemlist)
3. Pourcentage de hard bounces parmi ces leads une fois en campagne
4. Y a-t-il des doublons (même email, plusieurs occurrences) ?
5. Y a-t-il des emails clairement role-based (info@, contact@, hello@) — à éviter

Pour chaque problème, donne-moi le volume et une recommandation
(nettoyage avant prochaine campagne, configuration d'un filtre en amont).
```

**Pourquoi c'est important** : un email personnel ou role-based = open rate qui chute + risque légal. Tes campagnes ne marcheront pas avec ce type de leads.

### Prompt 3.3 — Convention de tagging et segmentation

```
Via MCP Lemlist, audite mon système de tags/segments sur les leads :

1. Combien de tags distincts j'utilise actuellement ?
2. Sont-ils cohérents ou y a-t-il des doublons sémantiques
   (ex : "saas-france" + "fr-saas" + "FrenchSaaS") ?
3. Y a-t-il des tags qui n'ont jamais été utilisés en segmentation ?
4. Recommandation : convention de tagging unifiée (proposition d'une
   nomenclature : {secteur}-{taille}-{role}-{statut})

Donne-moi une proposition de re-tagging cohérent, je valide.
Ne touche à aucun tag avant validation.
```

**Pourquoi c'est important** : sans tagging cohérent, tu ne peux pas segmenter, donc tu ne peux pas personnaliser, donc tu ne peux pas A/B tester.

---

## Phase 4 — Structuration des templates et séquences (45 min)

**Objectif** : t'équiper de templates testés et d'une convention de nommage qui te suivra pour toujours.

### Prompt 4.1 — Audit des templates existants

```
Via MCP Lemlist, parcours toutes mes campagnes des 90 derniers jours
et identifie :

1. Top 5 templates par reply rate (les gagnants — à étudier et capitaliser)
2. Bottom 5 templates par reply rate (les morts — à comprendre et bannir)
3. Pour chaque template gagnant : longueur, structure (PAS / BAB / autre),
   sujet, présence de personalisation au-delà du {firstName}
4. Pour chaque template mort : qu'est-ce qui cloche selon toi (longueur,
   ton, copy, personalisation, sujet) ?

Termine par : "Sur les patterns gagnants identifiés, voici les 3
ingrédients communs : [...]". Ces ingrédients deviendront ma convention
de base pour les futurs templates.
```

**Pourquoi c'est important** : si tu sais ce qui marche chez TOI, tu n'as plus à deviner. Tu reproduis.

### Prompt 4.2 — Convention de nommage des campagnes

```
Via MCP Lemlist, audite les noms de mes campagnes actuelles :

1. Y a-t-il une convention identifiable (ou c'est anarchique) ?
2. Top 10 noms — sont-ils explicites au regard d'un nouvel arrivant ?

Propose-moi une convention de nommage cohérente, type :
{YYYY-MM}-{segment}-{angle}-{vague}

Exemples :
- 2026-05-saas-france-onboarding-V1
- 2026-05-industrie-aero-pricing-V2

Donne-moi la convention proposée + une justification de chaque
composant. Je valide avant qu'on l'applique aux futures campagnes
(pas de renommage rétroactif).
```

**Pourquoi c'est important** : à 50 campagnes archivées, sans nomenclature claire, tu ne retrouves plus rien et tu refais 3 fois la même.

### Prompt 4.3 — Préparation d'un template-cadre pour la prochaine campagne

```
Sur la base des patterns gagnants identifiés en Prompt 4.1, prépare-moi
un template-cadre pour ma prochaine campagne, avec :

1. Sujet (3 variantes A/B/C à tester)
2. Email 1 (step 1) : 80-120 mots max, structure {framework},
   personalisation variable au-delà du {firstName}
3. Email 2 (step 2, J+4) : 50-80 mots, angle différent du step 1,
   pas de "Je relance suite à mon email"
4. Email 3 (step 3, J+10) : 40-60 mots, soit "valeur ajoutée"
   (une ressource), soit "break-up"

Ne lance aucune campagne. Présente-moi juste le template. Je valide
ou je raffine avant de créer la campagne dans Lemlist.
```

**Pourquoi c'est important** : tu démarres la prochaine campagne avec un template structuré sur tes propres patterns gagnants. Pas du modèle générique recopié sur internet.

---

## Phase 5 — Automation minimale (20 min)

**Objectif** : mettre en place les 3 automatismes Lemlist qui garantissent que rien ne pourrira en continu.

### Prompt 5.1 — Lemwarm permanent sur chaque mailbox active

```
Via MCP Lemlist, pour chaque mailbox qui envoie en campagne :

1. Vérifie que Lemwarm est ACTIF (pas juste configuré, mais actif au sens
   "envoie réellement des emails de warm-up chaque jour")
2. Vérifie que le volume warm-up est calibré : minimum 20% du volume
   campagne pendant les 3 premiers mois, puis 10-15% en cruise

Si Lemwarm est OFF sur une mailbox active, ALERTE immédiate :
- Risque : brûlage du domaine en 2-3 semaines
- Action recommandée : réactivation immédiate de Lemwarm

Ne réactive rien automatiquement, propose-moi la commande exacte
(ou les clics dans l'UI) et je valide.
```

**Pourquoi c'est important** : Lemwarm est le contrat d'assurance de ton domaine. Désactivé = bombe à retardement.

### Prompt 5.2 — Workflow de stop automatique sur reply

```
Via MCP Lemlist, vérifie sur chaque campagne active :

1. Le réglage "Stop on reply" est-il bien activé ?
2. Le réglage "Stop on reply on any campaign" est-il activé pour éviter
   qu'un lead qui répond sur campagne A reste actif sur campagne B ?
3. Le réglage "Reply detection threshold" (Lemlist par défaut détecte
   les replies hors auto-responder) est-il configuré correctement ?

Si une de ces 3 protections n'est pas active sur une campagne,
ALERTE et recommandation.

Ne touche aux réglages qu'après mon OK.
```

**Pourquoi c'est important** : un lead qui te répond et reçoit la suite de la séquence = expérience désastreuse et signal "Lemlist amateur" pour ton prospect.

### Prompt 5.3 — Workflow d'export des replies vers HubSpot (si applicable)

```
Si MCP HubSpot est aussi connecté à ce compte Claude, vérifie l'intégration
Lemlist → HubSpot :

1. Les leads qui répondent à une campagne Lemlist sont-ils automatiquement
   poussés vers HubSpot (création contact + création deal ou tâche) ?
2. Si oui, dans quel pipeline / stage atterrissent-ils ?
3. Si non, recommande la configuration de l'intégration native Lemlist-HubSpot

Si l'intégration n'est pas configurée, dis-moi quelle est la perte
estimée (combien de replies non-traqués dans HubSpot dans les 90 derniers
jours, en croisant les données des deux côtés).

Ne configure rien automatiquement.
```

**Pourquoi c'est important** : sans cette intégration, les replies Lemlist meurent dans Lemlist au lieu de devenir des deals trackés. Tu perds entre 30 et 60% de tes opportunités sans le savoir.

---

## Phase 6 — Maintenance continue

**Objectif** : éviter que tout ce qu'on vient de faire ne se dégrade en 3 mois.

### Prompt 6.1 — Routine hebdomadaire (10 min le lundi)

```
On est lundi. Fais-moi la check hebdo de mon Lemlist via MCP.
Vérifie et liste :

1. Performance des 7 derniers jours par campagne active
   (open rate / reply rate / bounce rate)
2. Mailboxes en alerte (score qui baisse, bounce qui monte, Lemwarm OFF)
3. Nouveaux unsubscribes de la semaine (à vérifier que blocklist
   globale est à jour)
4. Nouveaux hard bounces (à supprimer des sources de leads pour ne
   pas réimporter)
5. Top 3 campagnes performantes vs Bottom 3 — quel pattern ?

Format de sortie : tableau synthétique en 1 page max. Je dois pouvoir
le lire en 3 minutes au café du lundi matin.
```

### Prompt 6.2 — Audit mensuel (45 min le premier vendredi du mois)

```
On entre dans un nouveau mois. Fais-moi l'audit mensuel complet de
mon Lemlist via MCP. Reprends la structure Phase 0 du playbook initial,
mais compare au mois précédent.

Points d'attention pour le mois :

1. Évolution du reply rate global (en hausse / stable / en baisse ?)
2. Évolution du bounce rate (un drift à la hausse = problème de sourcing)
3. Évolution du score de réputation des mailboxes
4. Volume cumulé d'envois — est-on dans une zone saine pour la
   maturité des domaines ?
5. Nouvelles campagnes lancées ce mois — performent-elles dès le départ
   ou ont-elles eu un démarrage difficile ?
6. Top template performant du mois — à capitaliser pour le mois prochain

Termine par : "Trois actions prioritaires à mener ce mois, par ordre
d'impact estimé."
```

---

## Anti-patterns à éviter pendant tout le set-up

- ❌ Laisser Claude pauser/reprendre une campagne sans validation explicite
- ❌ Désactiver Lemwarm pour économiser des envois (= brûlage domaine garanti)
- ❌ Envoyer en cold depuis ton domaine principal (utilise toujours un sub-domain dédié)
- ❌ Ignorer un soft bounce répété (ça devient un hard bounce ensuite)
- ❌ Ajouter manuellement des contacts dans la blocklist en masse sans audit
- ❌ Multi-séquencer le même prospect (= harcèlement RGPD-limite)
- ❌ Lancer une campagne sur une mailbox dont la réputation est en baisse
- ❌ Augmenter brutalement le volume d'envois d'une mailbox jeune (warm-up trop court)

---

## Comment utiliser ce playbook en pratique

1. Copier-colle UN prompt à la fois dans Claude.ai (Project Cold Reach avec MCP Lemlist connecté)
2. Lis attentivement la réponse de Claude
3. VALIDE explicitement avant toute modification (Claude doit te demander)
4. Garde une trace dans une note de chaque action effectuée (utile pour le bilan mensuel)
5. N'enchaîne pas tous les prompts d'une traite — fais une pause après chaque phase

## Si tu n'as que 30 minutes devant toi

Fais Phase 0 + Phase 1 (prompts 1.1, 1.2, 1.4). Tu repartiras avec :
- Une vue d'ensemble de ton compte Lemlist
- L'état de ton infra DNS (DKIM/SPF/DMARC) validé
- L'état de Lemwarm sur tes mailboxes
- Une blocklist globale auditée

C'est le minimum vital pour ne pas brûler ton domaine. Le reste peut attendre la semaine prochaine.

---

## Différences avec le playbook HubSpot (pourquoi ces deux playbooks sont complémentaires)

| Domaine | Playbook HubSpot | Playbook Lemlist |
|---|---|---|
| Sujet central | Données et structuration du CRM | Infrastructure d'envoi et performance |
| Risque principal | Données pourries → forecast faux | Domaine brûlé → plus aucune campagne possible |
| Validation humaine sur | Modifications de contacts/companies/deals | Pauses de campagne, Lemwarm, DNS |
| Phase 1 critique | Hygiène contacts (no email, hard bounce, ghost) | Hygiène délivrabilité (DKIM/SPF/DMARC, Lemwarm) |
| Output final | CRM prêt à recevoir une campagne | Compte Lemlist prêt à envoyer une campagne |

Les deux playbooks se font dans cet ordre : **HubSpot d'abord** (préparer la réception), **Lemlist ensuite** (préparer l'envoi). Une campagne réussie repose sur les deux étant au carré.