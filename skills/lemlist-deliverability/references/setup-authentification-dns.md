# Setup authentification DNS — SPF, DKIM, DMARC, BIMI

> Référence chargée à la demande par la skill `lemlist-deliverability`. Détail des protocoles d'authentification email avec exemples de records DNS pour un sub-domain outbound.

---

## Sommaire

- [Pourquoi ces 3 protocoles sont obligatoires en 2026](#pourquoi)
- [SPF (Sender Policy Framework)](#spf)
- [DKIM (DomainKeys Identified Mail)](#dkim)
- [DMARC (Domain-based Message Authentication, Reporting & Conformance)](#dmarc)
- [BIMI (Brand Indicators for Message Identification)](#bimi)
- [Ordre d'implémentation recommandé](#ordre)
- [Vérification](#verification)

---

## Pourquoi ces 3 protocoles sont obligatoires en 2026

Depuis février 2024, **Gmail et Yahoo exigent** SPF + DKIM + DMARC pour les expéditeurs qui envoient plus de 5000 emails/jour. En 2026, le seuil descend et l'exigence touche tous les expéditeurs sérieux.

Sans ces 3 protocoles :
- **Spam folder direct** chez Gmail, Yahoo, Outlook
- **Suspension automatique** si tu passes le seuil 5000/jour sans setup
- **Bounce rate qui explose** (Gmail rejette à la source)

Les 3 protocoles fonctionnent ensemble. Un seul ne suffit pas.

---

## SPF (Sender Policy Framework)

### Définition

Enregistrement DNS qui liste les serveurs autorisés à envoyer du mail au nom de ton domaine.

Quand Gmail reçoit un email prétendant venir de `seb@outreach.koeki.fr`, il regarde le SPF de `outreach.koeki.fr` et vérifie que l'IP émettrice est dans la liste.

### Type d'enregistrement DNS

`TXT` à la racine du sous-domaine.

### Exemple pour un sub-domain outbound utilisé avec Lemlist

```
outreach.koeki.fr.    IN    TXT    "v=spf1 include:_spf.google.com include:spf.lemlist.app ~all"
```

Décomposition :
- `v=spf1` : version SPF
- `include:_spf.google.com` : si tu envoies aussi depuis Google Workspace
- `include:spf.lemlist.app` : autorise Lemlist (à confirmer dans la doc Lemlist actuelle)
- `~all` : tout le reste = soft fail (tolérant). À durcir en `-all` (hard fail) une fois sûr du setup.

### Vérification

[mxtoolbox.com/spf.aspx](https://mxtoolbox.com/spf.aspx) → entrer ton domaine sender.

### Anti-patterns SPF

- ❌ Plus de 10 lookups DNS dans un seul SPF (limite RFC) — utiliser un SPF flattener si nécessaire
- ❌ Plusieurs records SPF sur le même domaine (invalide — fusionner en un seul)
- ❌ `+all` au lieu de `~all` ou `-all` (autorise n'importe quoi — équivalent à pas de SPF)
- ❌ Oublier d'inclure le serveur qui envoie réellement les emails

---

## DKIM (DomainKeys Identified Mail)

### Définition

Signature cryptographique des emails sortants. Prouve que l'email n'a pas été altéré et qu'il vient bien du domaine signataire.

### Comment ça marche

1. Lemlist génère une paire de clés (privée + publique)
2. La clé publique est publiée dans le DNS du sender (`TXT` enregistrement avec un selector)
3. La clé privée signe chaque email sortant
4. Gmail récupère la clé publique via DNS et vérifie la signature

### Type d'enregistrement DNS

`TXT` à `[selector]._domainkey.outreach.koeki.fr`

### Exemple

Lemlist te fournit un selector (par exemple `lemlist1`) et un record :

```
lemlist1._domainkey.outreach.koeki.fr.    IN    TXT    "v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4..."
```

(la clé publique réelle est plus longue — 1024 ou 2048 bits)

### Vérification

[mxtoolbox.com/dkim.aspx](https://mxtoolbox.com/dkim.aspx) → entrer selector + domaine.

### Anti-patterns DKIM

- ❌ Clé < 1024 bits (trop faible — utiliser 2048)
- ❌ Selector unique pour plusieurs services (rotation impossible)
- ❌ Oublier de mettre à jour la clé après une rotation chez le provider

---

## DMARC (Domain-based Message Authentication, Reporting & Conformance)

### Définition

Politique qui dit aux serveurs de réception quoi faire des emails qui échouent SPF ET/OU DKIM. Aussi : génère des rapports d'authentification.

### Type d'enregistrement DNS

`TXT` à `_dmarc.outreach.koeki.fr`

### Exemple — politique de monitoring (début)

```
_dmarc.outreach.koeki.fr.    IN    TXT    "v=DMARC1; p=none; rua=mailto:dmarc-reports@koeki.fr; pct=100"
```

Décomposition :
- `v=DMARC1` : version
- `p=none` : politique = monitoring uniquement (pas d'action sur les emails non conformes)
- `rua=mailto:...` : adresse pour recevoir les rapports agrégés (à analyser pour identifier les sources non autorisées)
- `pct=100` : 100 % des emails concernés par la politique

### Évolution progressive de la politique

| Phase | Politique | Quand passer à la suivante |
|---|---|---|
| **Phase 1** (monitoring) | `p=none` | 2-4 semaines avec rapports propres |
| **Phase 2** (quarantine) | `p=quarantine` | 2-4 semaines stables |
| **Phase 3** (reject) | `p=reject` | Phase finale, à maintenir |

**Important 2026** : Gmail et Yahoo exigent désormais `p=quarantine` minimum pour les expéditeurs > 5000/jour. `p=none` ne suffit plus.

### Anti-patterns DMARC

- ❌ Sauter directement à `p=reject` sans phase de monitoring (risque de bloquer des emails légitimes mal authentifiés)
- ❌ `rua` qui pointe vers une adresse jamais lue (rapports perdus, alerte sur problème ratée)
- ❌ `pct=100` dès le départ en `p=reject` (préférer `pct=10` puis `pct=50` puis `pct=100`)

---

## BIMI (Brand Indicators for Message Identification)

### Définition

Standard émergent (en cours de déploiement 2025-2026) qui affiche ton logo dans la boîte de réception du destinataire (chez Gmail surtout).

### Pré-requis

- DMARC à `p=quarantine` ou `p=reject` (donc setup complet avant d'envisager BIMI)
- Certificat VMC (Verified Mark Certificate) émis par DigiCert ou Entrust — payant, ~1000-2000 €/an
- Logo au format SVG conforme (BIMI-compliant)

### Type d'enregistrement DNS

`TXT` à `default._bimi.outreach.koeki.fr`

```
default._bimi.outreach.koeki.fr.    IN    TXT    "v=BIMI1; l=https://koeki.fr/logo-bimi.svg; a=https://koeki.fr/vmc.pem"
```

### Quand l'implémenter

Pas une priorité initiale. À envisager une fois DMARC à `p=reject` stable depuis 3+ mois, et si le ROI marketing du logo en inbox vaut les ~2 k€/an de VMC.

---

## Ordre d'implémentation recommandé

1. **Créer le sub-domain dédié** (`outreach.koeki.fr` ou équivalent) — chez ton registrar DNS
2. **Configurer SPF** sur ce sub-domain (1ère semaine)
3. **Configurer DKIM** avec selector fourni par Lemlist (1ère semaine)
4. **Configurer DMARC** en `p=none` (1ère semaine)
5. **Démarrer Lemwarm** sur ce sub-domain (2-4 semaines)
6. **Analyser rapports DMARC** pendant 2-4 semaines, corriger les anomalies
7. **Passer DMARC en `p=quarantine`** une fois les rapports propres
8. **Atteindre cruise speed** 30-50/jour/mailbox
9. **Passer DMARC en `p=reject`** une fois cruise stable depuis 2-4 semaines
10. **Envisager BIMI** si ROI justifié (optionnel)

---

## Vérification

Après chaque modification DNS :

1. **Attendre la propagation DNS** (15 min à 48 h selon TTL et FAI)
2. **MXToolbox** : `mxtoolbox.com/SuperTool.aspx` → entrer domaine, tester SPF / DKIM / DMARC séparément
3. **Mail-tester.com** : envoyer un email test, recevoir un score sur 10 (cible : 10/10)
4. **Google Postmaster Tools** : vérifier que l'authentification est bien reconnue (peut prendre quelques jours)

---

**Source méthode** : compilation Kōeki 2026 (RFC 7208 / 6376 / 7489 + doc Lemlist + doc Google / Microsoft + best practices outbound 2025-2026). Aucun contenu copié de sources tierces.
