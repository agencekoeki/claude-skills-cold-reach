# Frameworks de cold copy — détail et limites

> Référence chargée à la demande par la skill `b2b-cold-copy-psy`. Détail de chaque framework du decision tree : structure, exemples bons/mauvais, limites éthiques, calibrage.

---

## Sommaire

- [Signal-Based — préféré 2026](#signal-based)
- [PAS — Problème / Agitation / Solution](#pas)
- [BAB — Before / After / Bridge](#bab)
- [Problem-Solution-Proof — ventes complexes industrielles](#problem-solution-proof)
- [AIDA — Attention / Intérêt / Désir / Action](#aida)
- [Tableau récap — quand utiliser quoi](#recap)

---

## Signal-Based

### Quand l'utiliser

Préféré 2026 dès qu'un signal d'intent existe. Supplante PAS, BAB et AIDA quand le signal est observable et récent (< 14 jours idéalement).

### Qu'est-ce qu'un signal d'intent observable

- Post LinkedIn du destinataire ou de son entreprise sur un sujet pertinent
- Hire annoncé d'un rôle qui suggère une initiative (Cloud Architect → migration cloud ; Head of SEO → refonte stratégie)
- Levée de fonds ou ouverture annoncée
- Mention publique d'un sujet (interview, podcast, conférence)
- Changement de poste récent (3-90 jours)
- Sortie d'un produit, refonte de site, partenariat annoncé

**Pas un signal valide** : démographique ("CMO de PME 50-200"), technographique seul ("utilise HubSpot"), ou inféré sans source publique.

### Structure

```
1. Mention du signal (1-2 phrases, source citée implicitement)
2. Observation métier que le signal suggère (1 phrase)
3. Hypothèse à valider (1 phrase, formulée comme question)
4. CTA bas-friction (1 phrase, question stratégique ou échange court)
```

### Exemple ✅ bon (Manager, secteur tech, signal LinkedIn récent)

> Sujet : Votre post sur la dette SEO post-migration
>
> J'ai vu votre post de la semaine dernière sur le casse-tête de retrouver vos positions Google après la migration. C'est un sujet qu'on a travaillé avec trois SaaS B2B comparables en 2025 (deux migrations vers Next.js, une vers Astro), et les patterns de récupération sont assez prévisibles si on attaque les bonnes pages dans les bonnes 6 semaines.
>
> Question rapide : votre courbe de récupération sur les 30 derniers jours, vous la trouvez normale ou inquiétante ?

### Exemple ❌ mauvais (signal absent, framework appliqué quand même)

> Sujet : Votre stratégie SEO
>
> J'ai vu votre profil LinkedIn et je pense que vous pourriez être intéressé par nos services SEO.

→ "J'ai vu votre profil" n'est pas un signal d'intent. C'est juste de la stalking déclarée. À refuser.

### Limites éthiques

- **OK** : citer un signal public récent et pertinent
- **Pas OK** : citer un signal de manière imprécise pour faire croire qu'on a fait des recherches qu'on n'a pas faites
- **Pas OK** : utiliser un signal trop personnel (information privée, vie familiale, santé)

---

## PAS

### Quand l'utiliser

Prospect avec un **problème connu, observable, documenté** dans son secteur. Particulièrement adapté au réengagement après contenu (téléchargement livre blanc, inscription événement) — moins au cold pur.

### Structure

```
1. Problème (1-2 phrases — factuel, pas dramatisé)
2. Agitation (1-2 phrases — conséquences réelles, pas catastrophisme)
3. Solution (2-3 phrases — angle ouvert, pas pitch)
```

### Exemple ✅ bon (Manager industriel, problème sectoriel connu)

> Sujet : Recrutement soudeurs qualifiés en chaudronnerie
>
> Le déficit de soudeurs certifiés EN ISO 9606-1 touche actuellement 78 % des chaudronneries françaises (étude UIMM 2025). Concrètement, c'est 3 à 6 mois de carnet de commandes refusé faute d'opérateurs.
>
> On a aidé Métallique Industrie (Loire) à reconstruire un pipeline de soudeurs en 4 mois via apprentissage + reconversion. Pas une recette miracle, plutôt une méthode qui combine 3 leviers — je vous l'envoie en une page si ça vous intéresse.

### Exemple ❌ mauvais (Agitation catastrophiste = manipulation)

> Si vous ne réglez pas votre problème de recrutement maintenant, votre entreprise va perdre des parts de marché irrémédiables et vous risquez de mettre la clé sous la porte d'ici 2 ans.

→ Catastrophisation = manipulation par la peur. Refuser de produire ce type de copy.

### Limites éthiques

- **OK** : nommer un problème réel, sourcer la gravité (étude récente, organisme reconnu)
- **Pas OK** : amplifier artificiellement la gravité ("c'est catastrophique", "vous allez fermer")
- **Pas OK** : Agitation sur des hypothèses non vérifiées chez ce prospect précis

---

## BAB

### Quand l'utiliser

Cold pur sans signal préalable, mais **le prospect doit être déjà conscient de l'After désirable**. Vente de transformation (passage d'un état à un autre).

Si le prospect n'a pas encore conscience de l'After, BAB ne fonctionne pas. Il faut d'abord rendre l'After visible (contenu, étude de cas, social proof) avant tout cold.

### Structure

```
1. Before — situation actuelle, observée ou hypothésée (1-2 phrases)
2. After — situation visée, désirable (1-2 phrases, concrète)
3. Bridge — comment on fait le pont (2-3 phrases, méthode, pas pitch)
```

### Exemple ✅ bon (IC marketing, transformation tooling)

> Sujet : Du reporting Excel au dashboard temps réel
>
> Beaucoup d'équipes marketing PME passent encore 4 à 6 heures par semaine à recompiler des chiffres Excel pour le comité de direction. Le rapport sort en retard, il est figé, et personne ne le lit en détail.
>
> L'alternative : un dashboard qui se met à jour seul, lu en 30 secondes par le comex, et qui libère ce mi-temps pour de la stratégie.
>
> On déploie ça en 3 semaines via Looker Studio + connexion HubSpot, sans dev. Tu veux un exemple de dashboard type que j'ai fait pour une PME comparable ?

### Limites éthiques

- **OK** : Before honnête, After concret et atteignable
- **Pas OK** : After vague ("croissance exponentielle", "transformation complète") qui survend le résultat
- **Pas OK** : Bridge qui occulte la complexité ("en 3 clics", "automatique" alors qu'il y a du travail réel)

---

## Problem-Solution-Proof

### Quand l'utiliser

Ventes complexes B2B industriel : ticket élevé (> 50 k€), cycle long (> 6 mois), multi-décideurs. La Preuve doit être **nominative et chiffrée**, pas un témoignage vague.

### Structure

```
1. Problème (1 phrase — hypothèse précise sur le prospect)
2. Solution (2-3 phrases — angle méthodologique)
3. Preuve (1-2 phrases — chiffre + nom de client comparable)
```

### Exemple ✅ bon (VP industriel, cycle long, ticket élevé)

> Sujet : Validation EN 9100 sur composants critiques
>
> Vous gérez probablement la validation EN 9100 sur vos composants critiques avec un mix tableurs internes + revues fournisseurs manuelles, comme la plupart des sites tiers.
>
> Notre approche : un workflow qualité tracé bout-en-bout, validé par audit AIRBUS en 2024, qui réduit le délai de validation de 6 à 2,5 semaines en moyenne.
>
> Chez Mécanique Précision (Toulouse, 180 collaborateurs, fournisseur Tier-2 Airbus), c'est passé de 11 à 4,2 semaines sur la chaîne complète.
>
> Une heure d'échange technique avec votre responsable qualité, pour voir si ça vaut une étude plus poussée ?

### Limites éthiques

- **OK** : preuve nominative avec accord client (toujours vérifier l'accord)
- **Pas OK** : "des clients de votre taille" sans nom — c'est de la preuve sociale floue, donc plus faible et limite éthique
- **Pas OK** : preuve sous NDA mentionnée en clair (vérifier avant utilisation)

---

## AIDA

### Quand l'utiliser

Communications **event-based** (lancements, invitations webinar, save-the-date conférence), communications de masse non personnalisées. À éviter en cold premium B2B 2026 — sonne daté.

### Structure

```
1. Attention — accroche (sujet + 1ère phrase)
2. Intérêt — pourquoi c'est pertinent pour le destinataire (1-2 phrases)
3. Désir — bénéfice clé / FOMO éthique (1-2 phrases)
4. Action — CTA clair (1 phrase)
```

### Exemple ✅ bon (event-based, invitation)

> Sujet : Mardi 18h — 30 min sur la migration SEO post-Next.js
>
> Vous l'avez vu sur LinkedIn : on organise un atelier mardi 18h sur la récupération SEO après migration vers un framework moderne. 30 minutes, 3 cas concrets, un Q&A.
>
> Si vous avez migré récemment ou si vous prévoyez de le faire, l'atelier dégage les pièges en amont — ça vous économise 6 mois de récupération.
>
> Inscription ici : [lien]. 30 places, on coupe à 25 pour garder de l'interaction.

### Limites éthiques

- **OK** : événement réel avec date, contenu, et limite de places vraie
- **Pas OK** : fausse rareté ("30 places" alors qu'il y en a 300)
- **Pas OK** : CTA empilés (inscription + livre blanc + démo + RDV)

---

## Tableau récap — quand utiliser quoi

| Framework | Signal d'intent | Problème connu | Vente complexe | Niveau hiérarchique typique | Sonne daté en 2026 ? |
|---|---|---|---|---|---|
| **Signal-Based** | OUI obligatoire | indifférent | indifférent | Tous niveaux | Non, préféré |
| **PAS** | non | OUI obligatoire | non spécifiquement | Manager / IC | Non si Agitation maîtrisée |
| **BAB** | non | non | non | Tous niveaux si After visible | Non |
| **Problem-Solution-Proof** | non requis | OUI | OUI obligatoire | VP / Manager | Non |
| **AIDA** | non | non | non | Communications de masse | Oui en cold B2B premium |

### Règle de priorité

1. Y a-t-il un signal d'intent observable ? → **Signal-Based**
2. Sinon, problème sectoriel documenté ? → **PAS** (Agitation maîtrisée)
3. Sinon, After désirable connu du prospect ? → **BAB**
4. Sinon, vente complexe ? → **Problem-Solution-Proof**
5. Sinon (event-based, communication de masse) → **AIDA**
6. Si rien de ce qui précède ne s'applique : **pas de cold direct**, passer par du contenu / du signal-building d'abord.

---

**Source méthode** : compilation Kōeki 2026 (Cialdini + travaux Lemlist + AWAI + benchmarks 2026 par secteur). Adapté au contexte francophone B2B industriel.
