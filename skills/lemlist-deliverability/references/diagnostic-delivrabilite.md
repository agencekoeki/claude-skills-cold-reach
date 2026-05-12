# Méthode de diagnostic délivrabilité — 5 étapes détaillées

> Référence chargée à la demande par la skill `lemlist-deliverability`. Méthode pas-à-pas pour diagnostiquer un problème de délivrabilité, avec outils et checklists.

---

## Sommaire

- [Vue d'ensemble — 5 étapes](#vue)
- [Étape 1 — Authentification DNS](#etape-1)
- [Étape 2 — Blacklists](#etape-2)
- [Étape 3 — Lemlist analytics](#etape-3)
- [Étape 4 — Réputation Gmail / Outlook](#etape-4)
- [Étape 5 — Synthèse et plan](#etape-5)
- [Causes probables courantes](#causes)

---

## Vue d'ensemble — 5 étapes

| Étape | Question à laquelle on répond | Outil principal |
|---|---|---|
| **1** | Mon authentification DNS est-elle correcte ? | MXToolbox, dmarcian |
| **2** | Mon domaine ou mes IPs sont-ils blacklistés ? | MXToolbox blacklist check |
| **3** | Mes KPI Lemlist sont-ils dans la norme ? | Lemlist dashboard |
| **4** | Comment Gmail et Outlook me notent-ils ? | Google Postmaster Tools, Microsoft SNDS |
| **5** | Synthèse + plan de remédiation | Compilation |

**Important** : faire les étapes **dans l'ordre**. Si l'étape 1 révèle un problème DNS bloquant, inutile d'aller plus loin avant de le corriger.

---

## Étape 1 — Authentification DNS

### Ce qu'on vérifie

- **SPF** : présent, valide, autorise les bonnes sources, pas de `+all`
- **DKIM** : présent, clé valide, selector correct
- **DMARC** : présent, politique cohérente (`p=quarantine` ou `p=reject` recommandé en 2026), `rua` lisible

### Comment vérifier

1. **MXToolbox SuperTool** : `mxtoolbox.com/SuperTool.aspx`
   - Entrer `outreach.koeki.fr` (ou ton sub-domain sender)
   - Tester `SPF Lookup`, `DKIM Lookup` (avec selector), `DMARC Lookup`
   - Chaque test doit renvoyer ✅ vert avec record valide

2. **Mail-tester.com** : envoyer un email de test à l'adresse fournie, recevoir un score sur 10
   - Score 10/10 : setup parfait
   - Score 8-9 : améliorations mineures
   - Score < 8 : problèmes à corriger avant tout le reste

### Pathologies courantes étape 1

- **SPF avec `+all`** : autorise n'importe quel sender → blacklist garantie. Correction : `~all` ou `-all`.
- **Pas de DKIM** : Gmail rejette en 2026 pour > 5000/jour. Correction : configurer selector + clé fournis par Lemlist.
- **DMARC en `p=none` permanent** : Gmail/Yahoo l'exigent en `p=quarantine` minimum maintenant. Correction : faire évoluer la politique (cf. `setup-authentification-dns.md`).
- **Plusieurs records SPF** : invalide → fusionner en un seul.

### Sortie de l'étape 1

```
✅ SPF : conforme
✅ DKIM : conforme (selector lemlist1)
⚠️ DMARC : présent mais p=none — à durcir
```

---

## Étape 2 — Blacklists

### Ce qu'on vérifie

- Le domaine sender (`outreach.koeki.fr`) n'est sur aucune blacklist majeure
- Les IPs des serveurs sender (Lemlist + Google Workspace ou Microsoft 365) ne sont pas blacklistées

### Comment vérifier

1. **MXToolbox blacklist check** : `mxtoolbox.com/blacklists.aspx`
   - Entrer le domaine sender
   - Vérifie ~100 blacklists publiques (Spamhaus, SURBL, URIBL, etc.)
   - Toute ligne ⚠️ ou ❌ = blacklist active

2. **Talos Intelligence** : `talosintelligence.com`
   - Vérifie la réputation Cisco Talos (utilisée par Microsoft / Cisco / etc.)
   - Catégories : Good / Neutral / Poor

3. **Outils complémentaires** : `dnsbl.info`, `multirbl.valli.org`

### Si une blacklist est détectée

- **Identifier la blacklist** (Spamhaus, SURBL, etc.)
- **Aller sur le site de la blacklist** pour comprendre la raison du listing
- **Demander delisting** via le formulaire dédié de cette blacklist (chaque blacklist a son process)
- **Documenter ce qu'on a changé** (corriger les causes — sinon re-listing rapide)

### Pathologies courantes étape 2

- **Spamhaus SBL/CSS/PBL** : impact majeur sur Gmail/Outlook. Delisting via spamhaus.org.
- **SURBL/URIBL** : généralement liés à des URLs spammy dans les emails. Vérifier le contenu.
- **Listing chez un fournisseur shared IP** : si Lemlist envoie depuis IPs partagées, le listing peut venir d'un autre client. Ouvrir un ticket Lemlist.

### Sortie de l'étape 2

```
✅ MXToolbox : aucune blacklist détectée
✅ Talos Intelligence : Good reputation
```

---

## Étape 3 — Lemlist analytics

### Ce qu'on vérifie

KPI dans Lemlist dashboard, vue `campaigns` :

| KPI | Cible | Alerte | Critique |
|---|---|---|---|
| **Open rate** | > 30 % | 15-30 % | < 15 % |
| **Reply rate** | > 5 % | 2-5 % | < 2 % |
| **Bounce rate (hard + soft)** | < 2 % | 2-5 % | > 5 % |
| **Bounce rate hard seul** | < 0,5 % | 0,5-2 % | > 2 % |
| **Spam complaint rate** | < 0,05 % | 0,05-0,1 % | > 0,1 % |
| **Unsubscribe rate** | < 0,5 % | 0,5-1 % | > 1 % |

### Sortie de l'étape 3

```
✅ Open rate : 34 % (cible atteinte)
⚠️ Reply rate : 3,2 % (en zone alerte — copy à revoir ?)
❌ Bounce rate : 6,8 % (critique — listes à nettoyer + warmup à ré-évaluer)
✅ Spam complaint : 0,02 %
```

---

## Étape 4 — Réputation Gmail / Outlook

### Ce qu'on vérifie

- **Google Postmaster Tools** : `postmaster.google.com`
  - Domain reputation (cible : High ou Medium)
  - IP reputation (cible : High)
  - Spam rate (cible : < 0,1 %)
  - Authentication results (cible : 100 % passing)
  - Encryption (cible : 100 % TLS)
  - Delivery errors (cible : minimal)

- **Microsoft SNDS** : `sendersupport.olc.protection.outlook.com/snds/`
  - Status : Green / Yellow / Red
  - Filter result : Spam %
  - Volume

### Pré-requis

- Ton domaine doit être enregistré dans Google Postmaster Tools (vérification DNS)
- Tu dois envoyer au moins 50-100 emails/jour pour avoir des données

### Pathologies courantes étape 4

- **Domain reputation "Bad"** : grillage avancé. Plan rescue obligatoire.
- **Spam rate > 0,3 %** : zone critique. Cause probable : contenu, ciblage, listes.
- **Authentication results < 100 %** : SPF ou DKIM échouent partiellement (souvent forwarding ou alias).

### Sortie de l'étape 4

```
✅ Google Postmaster : Domain reputation = High, Spam rate = 0,03 %
✅ Microsoft SNDS : Status = Green
```

---

## Étape 5 — Synthèse et plan

### Format de la synthèse

```
# Diagnostic délivrabilité — outreach.koeki.fr — 2026-05-12

## État du setup
[Tableau récap des 4 étapes avec ✅ / ⚠️ / ❌]

## Causes probables identifiées
1. [Cause principale] — basée sur [étape N qui l'a révélée]
2. [Cause secondaire si applicable]

## Trois corrections prioritaires
1. **[Correction]** — effort : F/M/E — impact : F/M/E — délai : X jours
   - Action concrète 1
   - Action concrète 2
2. ...
3. ...

## Plan de monitoring post-correction
- Re-vérification étape 1 : J+2
- Re-vérification étape 2 : J+7
- Re-vérification étape 3 : J+14 (besoin de volume)
- Re-vérification étape 4 : J+30 (Google Postmaster met du temps)

## Risques résiduels
[Si plan partiel ou si certains items dépendent de tiers]
```

---

## Causes probables courantes — pattern matching

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Open rate < 15 % brutalement | Grillage domaine | Étape 4 |
| Bounce rate > 5 % | Listes pourries OU warmup raté | Étape 3 + audit listes |
| Spam complaint > 0,3 % | Contenu spammy OU ciblage hors ICP | Audit copy + audit listes |
| Tous emails en spam Gmail | DMARC absent ou cassé | Étape 1 |
| Mailbox suspendu Lemlist | Bounce > 10 % récent OU plainte | Étape 3 + support Lemlist |
| Réputation Google Postmaster "Bad" | Volume trop haut trop vite | Plan rescue (cf. warm-up-protocole.md) |

---

**Source méthode** : compilation Kōeki 2026 (méthode d'audit délivrabilité B2B 2024-2026 + doc Lemlist + Google Postmaster Tools + Microsoft SNDS + retours terrain). Aucun contenu copié de sources tierces.
