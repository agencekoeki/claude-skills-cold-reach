---
name: lemlist-deliverability
description: Diagnostic, audit et rescue de la délivrabilité email B2B outbound pour les utilisateurs de Lemlist (et plateformes outbound avec MCP) en contexte francophone. À utiliser IMPÉRATIVEMENT chaque fois que l'utilisateur veut "améliorer la délivrabilité", "réparer mon domaine sender", "comprendre pourquoi mes emails finissent en spam", "configurer DKIM SPF DMARC", "warm-up mon domaine", "sauver un domaine grillé", "diagnostiquer une chute de taux d'ouverture", "audit setup Lemlist", "mailbox bloqué", "remettre mon sender en bonne santé". Déclencher aussi si l'utilisateur signale une chute brutale de réponses ou d'ouvertures, un mailbox bloqué, des bounces qui explosent, ou un message d'erreur Lemlist sur l'envoi. Touche aux objets Lemlist : campaigns, sequences, mailboxes, Lemwarm. Mode socratique activable pour faire émerger le diagnostic chez l'utilisateur.
---

# lemlist-deliverability

Skill de diagnostic, d'audit et de rescue de la délivrabilité email B2B outbound. Calibrée pour les utilisateurs de Lemlist en contexte francophone, mais les principes s'appliquent à toute plateforme outbound (Instantly, Smartlead, Reply.io, Outreach). Touche aux objets Lemlist : `campaigns`, `sequences`, `mailboxes`, `Lemwarm`, et aux fondamentaux DNS (SPF / DKIM / DMARC / BIMI).

> ⚠️ **Note d'attribution honnête (étage 4 #6)** : cette skill a été produite en mode NATIVE COMPILÉ AUTONOME pendant la session du 2026-05-12. Inspiration méthodologique du pattern *audit / plan / execute* de [github.com/TomGranot/hubspot-admin-skills](https://github.com/TomGranot/hubspot-admin-skills) et de la culture délivrabilité Lemlist publique ([lemlist.com/claude-skills](https://www.lemlist.com/claude-skills), [help.lemlist.com](https://help.lemlist.com)). **Aucun contenu copié.** Notre angle francophone B2B (configuration FR-européenne, contraintes RGPD, sub-domains type `.fr` ou `.eu`, MAJ 2026 sur DMARC reject obligatoire pour Gmail/Yahoo) est notre apport propre. Validation Sébastien à venir.

## Pourquoi cette skill existe

La délivrabilité est ce qui détermine si tes emails arrivent en inbox ou en spam — pas ton copy. Tu peux écrire le meilleur cold email du monde (cf. skill `b2b-cold-copy-psy`), si ta délivrabilité est cassée, **personne ne le lira**. Trois pathologies récurrentes en B2B outbound francophone :

1. **DNS mal configuré.** SPF, DKIM, DMARC absents ou incohérents. Symptôme : taux d'ouverture < 20 %, bounces > 5 %, déclassement Gmail.
2. **Warm-up négligé.** Nouveau domaine ou mailbox passé à 50+ emails/jour dès le premier jour. Symptôme : blacklist sous 7-14 jours, domaine grillé.
3. **Domaine principal utilisé pour outbound.** Pas de sub-domain dédié → si on grille la réputation, on grille `koeki.fr` aussi, donc on grille les emails commerciaux légitimes (clients, partenaires, équipe).

Cette skill répond aux trois en posant un diagnostic structuré (étapes objectives), un protocole de warm-up calibré, et une méthode de rescue d'un domaine grillé.

**Cette skill est invoquée depuis les playbooks Lemlist** du repo (notamment `playbook-setup-lemlist-outreach.md` Phase 1 — setup DNS — et `playbook-deliverability-rescue.md` — récupération d'un domaine en difficulté). Elle est aussi référencée par `b2b-cold-copy-psy` pour la partie infrastructure technique.

## Méthode / Principes centraux

**Principe 1 — Diagnostic avant action.** Tout problème de délivrabilité a une cause objective (DNS cassé, warmup raté, bounces explosés, contenu spammy). On diagnostique d'abord, on agit ensuite. Pas de "essayons quelque chose et on verra".

**Principe 2 — Mesurer empiriquement, pas dogmatiquement.** Les KPI délivrabilité (open rate, bounce rate, spam complaint rate) sont **observables et tracés** dans Lemlist + Google Postmaster Tools + MXToolbox. Si l'utilisateur parle de délivrabilité sans données chiffrées, on commence par les récupérer.

**Principe 3 — Sub-domain dédié, toujours.** Jamais le domaine principal pour outbound. C'est non-négociable. Sub-domain dédié (`outreach.koeki.fr`, `mail.koeki.fr`) → si grillage, on grille un asset jetable, pas le bien le plus précieux.

## Diagnostic — méthode en 5 étapes

Détail dans `references/diagnostic-delivrabilite.md`. Vue d'ensemble :

| Étape | Action | Outil |
|---|---|---|
| **1** | Vérifier authentification DNS (SPF, DKIM, DMARC) | [mxtoolbox.com](https://mxtoolbox.com), [dmarcian.com](https://dmarcian.com) |
| **2** | Vérifier blacklists du domaine et IP sender | MXToolbox blacklist check, [Talos Intelligence](https://talosintelligence.com) |
| **3** | Analyser Lemlist analytics (open, reply, bounce, spam complaint rates) | Lemlist dashboard, vue `campaigns` |
| **4** | Analyser réputation Gmail/Outlook | [Google Postmaster Tools](https://postmaster.google.com), [Microsoft SNDS](https://sendersupport.olc.protection.outlook.com/snds/) |
| **5** | Identifier cause probable + plan de remédiation | Synthèse |

## Calibrage selon le contexte

| Contexte | Setup recommandé | Volume cruise |
|---|---|---|
| **Nouveau domaine + nouveau sender** | Sub-domain dédié + warm-up Lemwarm 4 semaines | 20-30 emails/jour/mailbox |
| **Domaine établi (≥ 1 an) + nouveau sender** | Sub-domain dédié + warm-up Lemwarm 2 semaines | 30-50 emails/jour/mailbox |
| **Domaine établi + sender établi + ramping** | Augmentation progressive (+ 20% / semaine) | jusqu'à 100-150/jour/mailbox max |
| **Domaine grillé (rescue)** | Pause 1-2 semaines + audit + re-warmup zéro | 5/jour puis progressif |

⚠️ **Volume cible** : 30-50/jour/mailbox est la cruise speed recommandée 2026. Au-delà de 100/jour/mailbox, la réputation se dégrade structurellement (même pour les domaines établis).

## Deux cas d'usage

### Cas d'usage 1 — DIAGNOSTIC complet d'un setup outbound

1. **Recueil contexte** : domaine sender utilisé, ancienneté, sub-domain ou non, volume actuel, plateforme (Lemlist confirmée ?), durée du warm-up effectué, KPI observés (open, reply, bounce, spam).
2. **5 étapes de diagnostic** appliquées dans l'ordre.
3. **Synthèse en matrice** avec gravité (mineur / majeur / bloquant).
4. **3 corrections prioritaires** proposées avec effort / impact.
5. **Validation utilisateur** avant toute action.

### Cas d'usage 2 — RESCUE d'un domaine grillé

1. **Stop envois immédiat** (1-2 semaines minimum, parfois 4).
2. **Audit complet** : DNS, blacklists, contenu envoyé, fréquence.
3. **Demande de delisting** des blacklists où applicable (formulaire spécifique par blacklist).
4. **Re-warmup de zéro** : 5/jour → progression lente sur 4-6 semaines.
5. **Reconfiguration DMARC progressive** : `p=none` → `p=quarantine` → `p=reject`.
6. **Si très grillé** : envisager changement de sub-domain (et garder `outreach1.koeki.fr` cramé en quarantaine pendant 3-6 mois).

## Voix et conventions

Cette skill hérite de `shell/SHELL.md`. Spécificités additionnelles :
- Vocabulaire technique précis : SPF (RFC 7208), DKIM (RFC 6376), DMARC (RFC 7489), BIMI (en cours de standardisation)
- Pas d'anglicisme inutile sauf termes consacrés (`bounce`, `inbox`, `spam folder`, `mailbox` sont OK car termes techniques de l'industrie ; `pain point`, `low-hanging fruit`, `quick wins` à bannir)
- Citation systématique des outils par leur nom (Lemlist, Lemwarm, MXToolbox, Google Postmaster Tools, Microsoft SNDS) — étage 4 #1

## Anti-patterns spécifiques lemlist-deliverability

Au-delà des anti-patterns universels de `shell/SHELL.md` :

- ❌ **Utiliser le domaine principal pour outbound** — on grille le domaine principal en cas de problème (`koeki.fr` au lieu de `outreach.koeki.fr`). Faute fondamentale.
- ❌ **Envoyer 50+ emails/jour dès le premier jour d'un nouveau sender** — bypass du warm-up = blacklist garantie sous 7-14 jours.
- ❌ **Ignorer les hard bounces** dans Lemlist — chaque hard bounce dégrade la réputation. Cleaner les listes avant chaque envoi.
- ❌ **Spam complaint rate > 0,1 %** sans réagir — c'est le facteur le plus pondéré par Gmail. Au-delà de 0,3 %, suspension automatique probable.
- ❌ **DMARC en `p=none` permanent** — c'est une politique de monitoring, pas de protection. À faire évoluer vers `p=quarantine` puis `p=reject`.
- ❌ **Tracking pixel sur les premiers emails de warm-up** — déclenche les filtres anti-spam quand le sender n'a pas encore de réputation.
- ❌ **Pièce jointe en cold email** — déclenche les filtres anti-spam quasi systématiquement. Lien vers doc partagée à la place.
- ❌ **Plus d'un lien par email** en cold — augmente le score spam.
- ❌ **Tester en envoyant à `info@koeki.fr` à toi-même** — Gmail traite ça comme suspect (self-send patterns).
- ❌ **Refonte du setup sans backup des configurations DNS actuelles** — risque de perdre des enregistrements MX critiques pour la réception mail.

## RGPD et déontologie outbound

Cette skill applique le cadre RGPD universel de `shell/SHELL.md §3`. Spécificités délivrabilité :

- **Email verifier obligatoire avant tout envoi** (NeverBounce, BriteVerify, Lemlist intégré). Envoyer à des adresses invalides = bounces = blacklists.
- **Liste de désinscription tenue à jour** : tout opt-out doit être respecté immédiatement et conservé pour preuve.
- **Pas de cold à des adresses personnelles** (`gmail.com`, `yahoo.fr`, `hotmail.com`, `free.fr`, `orange.fr`) — adresse pro nominative uniquement.
- **Mention LCEN obligatoire** en pied de mail.
- **Pas d'achat de bases scrapées non conformes** — la délivrabilité va exploser sur des emails morts ou hostiles.

## Anti-dépendance cognitive

⚠️ Si tu sens que l'utilisateur t'invoque pour chaque variation de bounce rate sans jamais consulter ses propres données ou apprendre les fondamentaux DNS — propose-lui le mode socratique. L'objectif : qu'il devienne capable de diagnostiquer seul son setup, pas qu'il te délègue chaque analyse.

Signal explicite : *"Tu m'as posé la même question 3 fois cette semaine sur des problèmes de délivrabilité. Tu veux qu'on passe en mode socratique pour que tu apprennes à lire ton Lemlist analytics + ton Google Postmaster Tools toi-même, plutôt que je te le décrypte à chaque fois ?"*

## Mode socratique

Cette skill est activable en mode socratique en disant "mode socratique", "fais-moi penser", "pose-moi les questions", ou "maïeutique sur ma délivrabilité".

En mode socratique, au lieu de produire le diagnostic ou le plan, tu poses 5-7 questions **spécifiques à la délivrabilité B2B outbound francophone**, une par une, en adaptant chaque question à la réponse précédente. À la fin, tu restitues ce que **l'utilisateur** a construit, puis tu lui proposes de formaliser dans le format de sortie standard.

### Banque de questions calibrées (piocher 5-7 selon contexte)

**Diagnostic — DNS et authentification** :
1. *"Tes enregistrements SPF, DKIM, DMARC — ils existent et sont conformes ? Tu peux me montrer le résultat de `mxtoolbox.com/SuperTool.aspx` sur ton domaine sender ? Si tu ne sais pas où regarder, c'est le premier signal que l'audit ne va pas commencer côté contenu, mais côté DNS."*

**Diagnostic — sub-domain ou domaine principal** :
2. *"Le domaine que tu utilises pour ton outbound — c'est ton domaine principal (`koeki.fr`) ou un sub-domain dédié (`outreach.koeki.fr`) ? Si c'est ton domaine principal, qu'est-ce qui se passe le jour où ta réputation s'écroule sur les emails clients existants ? Tu as un plan B ?"*

**Diagnostic — warm-up effectif** :
3. *"Tu as warm-up combien de jours avant ton premier envoi à 30+/jour ? Si la réponse est 'on a juste créé le compte hier' ou 'j'ai utilisé Lemwarm mais 5 jours seulement', c'est l'explication probable de tes problèmes — testable en quelques minutes via Lemlist analytics."*

**Hypothèse — bounces et hygiène listes** :
4. *"Ton bounce rate sur les 30 derniers jours — tu peux me l'afficher (vue `campaigns` Lemlist) ? Au-delà de 2 %, on est en zone alerte. Au-delà de 5 %, blacklisting imminent. Et est-ce que tu passes tes listes par un email verifier avant envoi ?"*

**Hypothèse — volume et cadence** :
5. *"Combien d'emails par jour par mailbox tu envoies actuellement ? Sur quels jours de la semaine, à quelle heure, avec quelle pause entre 2 emails ? Au-delà de 100/jour/mailbox tu te grilles structurellement, même si ton setup DNS est parfait."*

**Décision — spam complaint comme baromètre** :
6. *"Ton spam complaint rate — tu le suis dans Google Postmaster Tools ? Au-delà de 0,1 %, c'est le KPI le plus pondéré par Gmail aujourd'hui. C'est le seul indicateur où 'un peu' suffit à tout casser."*

**Méta — toujours en dernier** :
7. *"Si tu devais expliquer à ton DG en 1 minute pourquoi votre taux d'ouverture est passé de 40 à 8 % en 3 semaines, tu dirais quoi ? Cette explication, c'est ton diagnostic — et si elle commence par 'on ne sait pas', c'est qu'on doit d'abord regarder les données avant de toucher quoi que ce soit."*

À la fin : *"OK, donc ce que tu as construit dans cette conversation, c'est : [synthèse en 5-7 lignes des éléments clés que l'utilisateur a apportés]. Tu veux ajuster quelque chose avant que je te formalise le plan de remédiation ?"*

## Format de sortie standardisé

### En mode DIAGNOSTIC

```
# Diagnostic délivrabilité — [domaine sender] — [date]

## État du setup
| Dimension | Statut | Gravité |
|---|---|---|
| SPF | [conforme/manquant/erroné] | ... |
| DKIM | ... | ... |
| DMARC | [p=none/quarantine/reject] | ... |
| Sub-domain dédié | [oui/non] | ... |
| Blacklists | [aucune/N listes] | ... |
| Warm-up effectué | [N jours] | ... |
| Bounce rate (30j) | X % | ... |
| Spam complaint rate | X % | ... |
| Reputation Google Postmaster | [bonne/moyenne/mauvaise] | ... |

## Cause probable identifiée
[1-3 causes principales avec justification]

## Trois corrections prioritaires
1. [Correction] — effort : [F/M/E] — impact : [F/M/E] — délai : [jours/semaines]
2. ...
3. ...

## Plan de remédiation détaillé
[À fournir après validation des 3 corrections]
```

### En mode RESCUE

```
# Plan de rescue — [domaine sender]

## Phase 1 — Stop & audit (1-2 semaines)
[Actions concrètes]

## Phase 2 — Réparation
[Actions concrètes]

## Phase 3 — Re-warmup
[Protocole détaillé]

## Phase 4 — Reprise progressive
[Conditions de reprise + KPI cibles]
```

## Workflow type

1. **Détection** : utilisateur déclenche par mots-clés ou signale chute open rate / mailbox bloqué.
2. **Branchement** : DIAGNOSTIC (setup OK ou en cours) ou RESCUE (domaine grillé).
3. **Cadrage** : 1 question groupée (domaine sender + sub-domain ou non + volume + plateforme + KPI observés) si mode PRODUIRE direct. En mode socratique, déroulé question par question.
4. **5 étapes de diagnostic** appliquées.
5. **Synthèse en matrice** avec gravité.
6. **Garde-fous** : RGPD vérifié, recommandations conservatrices (ne jamais recommander une action irréversible sans validation explicite).
7. **Sortie** dans le format standardisé.

## Question pour démarrer si manque de contexte

Si tu ne sais pas par où commencer, demande :
> *"Avant que je diagnostique : c'est un audit préventif, ou tu observes déjà un problème ? Si problème, donne-moi en une ligne : ton domaine sender (avec sub-domain ou principal ?), ton volume actuel, et le KPI qui t'inquiète (open rate / bounce rate / spam complaint / mailbox bloqué)."*

## Référentiel

- `references/setup-authentification-dns.md` — détail SPF, DKIM, DMARC, BIMI avec exemples de records DNS
- `references/warm-up-protocole.md` — protocole de warm-up step-by-step (nouveau domaine, ramping, rescue)
- `references/diagnostic-delivrabilite.md` — méthode 5 étapes détaillée + outils + checklists
- [help.lemlist.com](https://help.lemlist.com) — doc Lemlist officielle
- [postmaster.google.com](https://postmaster.google.com) — Google Postmaster Tools (réputation Gmail)
- [mxtoolbox.com](https://mxtoolbox.com) — vérification DNS, blacklists
- [dmarcian.com](https://dmarcian.com) — DMARC checker / analyzer
