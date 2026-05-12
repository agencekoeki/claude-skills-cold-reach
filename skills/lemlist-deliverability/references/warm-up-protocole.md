# Protocole de warm-up — Lemwarm et best practices 2026

> Référence chargée à la demande par la skill `lemlist-deliverability`. Protocole détaillé de warm-up d'un domaine outbound, du nouveau domaine au rescue post-grillage.

---

## Sommaire

- [Pourquoi le warm-up est non-négociable](#pourquoi)
- [Cas 1 — Nouveau sub-domain + nouveau mailbox](#cas-1)
- [Cas 2 — Domaine établi + nouveau mailbox](#cas-2)
- [Cas 3 — Ramping (montée en charge progressive)](#cas-3)
- [Cas 4 — Rescue après grillage](#cas-4)
- [Indicateurs de fin de warm-up](#indicateurs)
- [Anti-patterns warm-up](#anti-patterns)

---

## Pourquoi le warm-up est non-négociable

Quand tu envoies depuis un nouveau domaine ou un nouveau mailbox, les FAI (Gmail, Yahoo, Outlook) n'ont **aucune réputation** sur toi. Ils observent ton comportement pour décider si tu es :
- Un sender légitime (cadence raisonnable, taux d'ouverture/réponse normaux, peu de bounces)
- Un spammeur (envoi massif d'un coup, taux d'ouverture nul, bounces énormes)

Sans warm-up : ils te classent par défaut "à surveiller" puis rapidement "spam" si tu envoies 50+/jour dès le premier jour.

Avec warm-up : ils observent une montée progressive avec des interactions positives → ils te classent "sender de confiance".

**Lemwarm** est l'outil de warm-up intégré à Lemlist. Il fait s'échanger ton mailbox avec un réseau d'autres mailboxes Lemlist, simulant des conversations réelles (ouvertures, réponses, marquage "pas spam").

---

## Cas 1 — Nouveau sub-domain + nouveau mailbox

### Pré-requis

- Sub-domain dédié configuré (cf. `setup-authentification-dns.md`)
- SPF / DKIM / DMARC en place
- Mailbox `seb@outreach.koeki.fr` créé chez ton provider (Google Workspace, Microsoft 365, ou autre)
- Mailbox connecté à Lemlist
- Lemwarm activé sur ce mailbox

### Protocole — 4 semaines minimum

| Semaine | Volume Lemwarm | Volume réel campagnes | Notes |
|---|---|---|---|
| **S1** | 10-15 emails/jour | **0** | Aucun envoi réel. Lemwarm seul. |
| **S2** | 20-30 emails/jour | **5-10/jour max** | Démarrage très progressif. |
| **S3** | 30-40 emails/jour | **10-20/jour** | Augmentation graduelle. |
| **S4** | 40-50 emails/jour | **20-30/jour** | Approche de la cruise speed. |
| **S5+** | 30-50 emails/jour (entretien) | **30-50/jour** | Cruise speed atteinte. |

### Vérifications à faire pendant le warm-up

- Open rate Lemwarm > 95 % (sinon problème setup)
- Aucun email Lemwarm en spam (vérifier en se mettant dans la peau d'un destinataire)
- Réputation Google Postmaster Tools : reste "Medium" ou "High" pendant S2-S4
- Pas de bounce hard sur les envois réels

### Cas FR — exemple

**Mécanique Précision Toulouse** crée `outreach.mecaniqueprecision.fr` pour son outbound. Configuration DNS faite en S0. Lemwarm démarre en S1 à 10/jour. Première campagne réelle à 5 contacts en S2. Atteint 30 contacts/jour en S5. Bounce rate stable à 1,2 %. Open rate campagnes à 38 % en S6.

---

## Cas 2 — Domaine établi + nouveau mailbox

### Contexte

Le domaine existe depuis 2+ ans, a une bonne réputation existante (utilisé pour les emails internes, transactionnels). Tu ajoutes un nouveau mailbox `seb@outreach.koeki.fr` pour outbound.

### Protocole — 2 semaines minimum

| Semaine | Volume Lemwarm | Volume réel campagnes | Notes |
|---|---|---|---|
| **S1** | 15-25 emails/jour | **5-10/jour max** | Réputation domaine déjà existante. |
| **S2** | 30-40 emails/jour | **15-25/jour** | Montée plus rapide possible. |
| **S3+** | 30-50 emails/jour | **30-50/jour** | Cruise speed. |

Plus rapide que le Cas 1 parce que la réputation du domaine porte le nouveau mailbox.

---

## Cas 3 — Ramping (montée en charge progressive)

### Contexte

Mailbox déjà chaud, sender en cruise speed (30-50/jour). Tu veux monter à 80-100/jour pour augmenter le volume.

### Protocole

Augmentation **+ 20 % / semaine** maximum :

| Semaine | Volume cible |
|---|---|
| S1 | 50/jour (baseline) |
| S2 | 60/jour |
| S3 | 72/jour |
| S4 | 86/jour |
| S5 | 100/jour |

⚠️ **Plafond pratique 2026** : 100-150/jour/mailbox est le maximum sans dégradation structurelle. Au-delà, créer un mailbox supplémentaire (multi-mailbox setup) plutôt que pousser plus haut.

### Indicateurs à monitorer pendant le ramping

- Open rate stable (pas de chute > 10 % au passage de S2 à S3)
- Bounce rate stable (< 2 %)
- Spam complaint rate stable (< 0,1 %)
- Pas de blacklisting

Si un de ces indicateurs dégrade → **stopper l'augmentation, revenir au palier précédent, attendre 2 semaines.**

---

## Cas 4 — Rescue après grillage

### Contexte

Domaine ou mailbox dégradé sévèrement (bounce > 5 %, blacklisting, déclassement Gmail). Plan de récupération.

### Phase 1 — Stop & audit (1-2 semaines)

- **Stopper tous les envois** depuis ce sender
- **Vérifier blacklists** (MXToolbox)
- **Vérifier DNS** (SPF/DKIM/DMARC corrects ?)
- **Auditer contenu envoyé** (déclencheurs spam ? listes pourries ?)
- **Demander delisting** des blacklists où possible (formulaire dédié par blacklist)

### Phase 2 — Réparation (1 semaine)

- **Corriger DNS** si problème identifié
- **Nettoyer listes** avec un email verifier (NeverBounce / BriteVerify)
- **Reconfigurer Lemlist** si nécessaire
- **Si DMARC en `p=reject`** : redescendre temporairement en `p=quarantine`

### Phase 3 — Re-warmup de zéro (4-6 semaines)

| Semaine | Volume Lemwarm | Volume réel |
|---|---|---|
| **S1** | 5/jour | **0** |
| **S2** | 10/jour | **0** |
| **S3** | 15-20/jour | **5/jour** |
| **S4** | 25-30/jour | **10/jour** |
| **S5** | 35-40/jour | **15-20/jour** |
| **S6+** | 40-50/jour | **20-30/jour (cruise)** |

Plus lent que le Cas 1 parce qu'on récupère une réputation négative — il faut surcompenser par du comportement exemplaire.

### Phase 4 — Si très grillé

Si après 6 semaines de re-warmup la réputation ne remonte pas :
- **Changer de sub-domain** (créer `outreach2.koeki.fr` ou `mail.koeki.fr`)
- **Laisser le sub-domain grillé en quarantaine** 3-6 mois (ne plus envoyer dessus)
- **Recommencer le Cas 1** sur le nouveau sub-domain

### Cas FR — exemple

**ETI plasturgie Drôme** envoie 80/jour depuis `contact@plasturgie-drome.com` (= domaine principal, ❌). En 3 semaines, taux d'ouverture chute de 32 % à 7 %. Diagnostic : domaine grillé + listes non vérifiées + DMARC en `p=none`. Plan :
- Phase 1 : stop 2 semaines, audit complet
- Phase 2 : création de `outreach.plasturgie-drome.com`, setup DNS, email verifier sur les listes
- Phase 3 : re-warmup 5 semaines depuis le nouveau sub-domain
- Reprise progressive cruise speed 30/jour à S+8

---

## Indicateurs de fin de warm-up

Le warm-up est terminé quand **tous** ces indicateurs sont au vert pendant 2 semaines consécutives :

- **Open rate Lemwarm** > 95 %
- **Reply rate Lemwarm** > 50 %
- **Bounce rate sur envois réels** < 2 %
- **Spam complaint rate** < 0,05 %
- **Google Postmaster Tools** : reputation "Medium" ou "High"
- **Microsoft SNDS** : reputation "Green" ou "Yellow"
- **Aucune blacklist** détectée par MXToolbox

Si un seul indicateur est dans le rouge, **prolonger le warm-up** d'une semaine et ré-évaluer.

---

## Anti-patterns warm-up

- ❌ **Bypass du warm-up** parce que "on a un domaine établi de 5 ans" → la réputation s'applique au couple domaine+mailbox+pattern d'envoi. Un nouveau mailbox sur un vieux domaine nécessite quand même un warm-up court.
- ❌ **Lemwarm + envoi réel simultanés dès J1** sans étapes progressives.
- ❌ **Stopper Lemwarm à la fin du warm-up** → Lemwarm doit rester actif à 30-40/jour en cruise pour entretenir la réputation.
- ❌ **Augmenter le volume après une baisse d'open rate** au lieu de stabiliser ou baisser.
- ❌ **Multi-mailbox sans warm-up individuel** → chaque nouveau mailbox a sa propre courbe de réputation.
- ❌ **Warm-up effectué un week-end ou pendant les vacances** (volume Lemwarm dépend du volume du réseau Lemwarm — moins de pairs actifs en période creuse → warm-up moins efficace).

---

**Source méthode** : compilation Kōeki 2026 (best practices outbound 2025-2026 + doc Lemlist + retours terrain missions outbound). Aucun contenu copié de sources tierces.
