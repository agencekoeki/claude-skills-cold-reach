# Kōeki Claude Skills B2B FR

> 🇫🇷 La première bibliothèque francophone pour **piloter HubSpot et Lemlist via Claude** — calibrée pour les équipes B2B non-techniques, mode socratique intégré, voix industrielle française.

[![Skills count](https://img.shields.io/badge/skills-7+-blue)](./skills)
[![Playbooks](https://img.shields.io/badge/playbooks-14+-green)](./playbooks)
[![Prompts orchestrés](https://img.shields.io/badge/prompts-150+-orange)](./playbooks)
[![License](https://img.shields.io/badge/license-MIT-green)](./LICENSE)
[![Claude.ai compatible](https://img.shields.io/badge/Claude.ai-compatible-blueviolet)](https://claude.ai)
[![Claude Code compatible](https://img.shields.io/badge/Claude%20Code-compatible-blueviolet)](https://claude.com/claude-code)
[![Made in France](https://img.shields.io/badge/Made%20in-France%20🇫🇷-blue)](https://koeki.fr)

Construit par **[Sébastien Grillot](https://www.linkedin.com/in/consultant-seo-ia-automatisation)** — co-fondateur de **[Kōeki Agency](https://koeki.fr)** — agence SEO & IA basée à Tarascon (PACA, France). Certifications Qualiopi, CII, France Num.

---

## Ce que ce repo fait concrètement

Tu as un compte HubSpot et/ou Lemlist. Tu veux les piloter via Claude (avec MCP) sans devenir admin technique. Tu veux des **prompts prêts à coller** qui font les opérations quotidiennes : audit, lancement de campagne, revue de pipeline, hygiène de données, A/B testing, gestion de replies.

Ce repo te donne **150+ prompts opérationnels** organisés en **14 playbooks** (set-up CRM, lancement campagne, audit, etc.) + **7 skills d'expertise B2B** (cold copy, personas, lead magnet, etc.) + **2 méta-prompts** qui génèrent des skills custom calibrées sur TON HubSpot ou TON Lemlist.

Le tout en français, calibré pour le B2B industriel européen, avec garde-fous RGPD natifs et **mode socratique** pour développer ta compétence au lieu de la déléguer aveuglément.

---

## Pourquoi ce repo existe

L'écosystème Claude Skills 2025-2026 est dominé par des bibliothèques anglophones, calibrées pour le SaaS américain, conçues pour Claude Code, et orientées "production déléguée" : tu demandes, Claude produit, tu valides.

Cette approche pose trois problèmes pour les équipes B2B francophones qui pilotent HubSpot et Lemlist :

1. **Décalage culturel et linguistique.** Les skills anglophones imposent un ton corporate américain qui ne fonctionne pas en B2B industriel français (cycles longs, multi-décideurs, vouvoiement, certifications normatives, RGPD).

2. **Décalage technique.** Les skills SaaS ne couvrent pas les contextes industriels : NDA, marchés publics, ITAR/EAR, certifications EN 9100, contraintes export.

3. **Décalage philosophique.** La "production déléguée" peut accélérer une équipe expérimentée, mais déresponsabilise une équipe en apprentissage. Personne ne forme l'humain pendant ce temps.

Cette bibliothèque répond aux trois — en se focalisant pragmatiquement sur **HubSpot et Lemlist** parce que c'est l'écosystème outbound B2B francophone le plus déployé.

---

## Notre cœur opérationnel : HubSpot et Lemlist

### Pourquoi ces deux outils en particulier

- **HubSpot** : le CRM le plus déployé en PME et mid-market B2B français. Connecteur MCP officiel Anthropic disponible. Couverture complète du cycle de vente.
- **Lemlist** : la plateforme d'outbound email B2B la plus populaire dans l'écosystème francophone. Connecteur MCP officiel Lemlist disponible (OAuth ou API key). Communauté française active.

Ces deux outils branchés à Claude via MCP couvrent ~90% des opérations d'une équipe commerciale et marketing B2B en PME française.

### Ce que tu peux faire avec les playbooks HubSpot

- ✅ Set-up complet de HubSpot avant ta première campagne outbound
- ✅ Lancement d'une campagne outbound depuis HubSpot (création deal, properties, listes, workflows)
- ✅ Revue hebdo de pipeline en 5 minutes
- ✅ Design d'un pipeline de deals B2B from scratch
- ✅ Segmentation par ICP — création de smart lists
- ✅ Reporting mensuel commercial structuré
- ✅ Hygiène de données avancée (post set-up)
- ✅ Tracking buying committee multi-décideurs sur deals long cycle

### Ce que tu peux faire avec les playbooks Lemlist

- ✅ Set-up complet de Lemlist avant ta première campagne
- ✅ Lancement d'une campagne (de l'ICP à l'envoi)
- ✅ Audit profond d'une campagne sous-performante
- ✅ Remontée d'un domaine sender en difficulté
- ✅ A/B testing systématique
- ✅ Génération de leads lookalike depuis closed-won HubSpot

### Plus deux méta-prompts pour personnaliser

- **`meta-prompt-hubspot-skill-creator`** : interview + lecture de TON HubSpot via MCP → génère une skill HubSpot custom calibrée sur ton portail, tes pipelines, tes properties, tes conventions.
- **`meta-prompt-lemlist-skill-creator`** : pareil pour Lemlist.

Tu passes ce méta-prompt à Claude en début de mission. En 30 minutes tu as une skill custom de ton compte. À chaque session future, Claude connaît ta maison.

---

## Ce qui rend ces playbooks et skills différents

### 🇫🇷 Voix industrielle B2B française

Vouvoiement, vocabulaire technique précis, preuves avant promesses, registre adapté aux cycles longs et aux buying committees multi-décideurs. Pas de "leverage", "synergies" ou autres anglicismes commerciaux. Pas de superlatifs creux.

### 🏗️ Architecture en couches explicite

Les composants s'empilent en 4 couches qui s'enrichissent l'une l'autre :

```
Couche 1 — Expertise générique           (7 skills B2B universelles)
   ↓
Couche 2 — Méta-prompts                  (génèrent des skills custom par entreprise)
   ↓
Couche 3 — Playbooks d'orchestration     (150+ prompts HubSpot/Lemlist orchestrés)
   ↓
Couche 4 — Références méthodologiques    (matière brute, méthodes validées)
```

Voir [ARCHITECTURE.md](./ARCHITECTURE.md) pour le détail.

### 🐚 Pattern Coquille/Hub (zéro redondance)

Chaque skill et playbook hérite d'une **Coquille** commune (voix, anti-patterns universels, garde-fous RGPD, format de sortie). Le contenu spécifique ne contient que ce qui lui est propre.

### 🧠 Mode socratique intégré (différenciation principale)

C'est notre vraie singularité. Sur chaque skill et chaque playbook, un mode **socratique** est activable. Au lieu de produire l'output, Claude pose les questions structurées qui font émerger la connaissance chez l'utilisateur.

> Ces skills et playbooks sont conçus pour devenir un peu moins utiles à chaque fois que tu les utilises.

### 📊 Évaluation continue intégrée

Chaque skill est livrée avec ses test cases (`evals/skill-name.json`) et un benchmark before/after. Pas de skill publiée sans validation quantitative.

### ⚖️ Éthique cognitive explicite

Frontière claire entre biais cognitifs éthiques et manipulation. Documentée par composant, vérifiable par utilisateur.

### 🇪🇺 RGPD français/européen explicite

Couverture complète : base légale d'intérêt légitime B2B, mentions obligatoires, droits du destinataire, cas particuliers industriels (NDA, marchés publics, défense, ITAR/EAR).

---

## Installation

### Sur Claude.ai (recommandé pour équipes non-techniques)

1. claude.ai → Settings → Capabilities → active "Code execution"
2. Connecte les MCP officiels :
   - HubSpot via le connecteur Anthropic
   - Lemlist via `https://app.lemlist.com/mcp` (OAuth)
3. Crée un Project "Cold Reach B2B"
4. Upload les SKILL.md + playbooks dans la knowledge base du Project
5. Lance une conversation et invoque par nom : *"Lance le playbook setup-crm-outreach"*

### Sur Claude Code (recommandé pour développeurs)

```bash
git clone https://github.com/agencekoeki/claude-skills-cold-reach.git
cp -r claude-skills-cold-reach/skills/* ~/.claude/skills/
```

---

## Roadmap

- **v0.1** (en cours) — Fondations : architecture, Coquille, 4 sous-agents, framework d'évaluation
- **v1.0** (Phase 2-3) — 7 skills d'expertise + 2 méta-prompts + 6 playbooks phare (3 HubSpot + 3 Lemlist)
- **v1.1** (Phase 4) — 8 playbooks restants + 5 références méthodologiques
- **v1.2** (Q3 2026) — Skills socratiques pures + extensions ClickUp / Pipedrive
- **v2.0** (2027) — Extension SEO francophone (E-E-A-T, YMYL, GEO)

---

## L'auteur

**Sébastien Grillot** est co-fondateur de [**Kōeki Agency**](https://koeki.fr), agence SEO et IA basée à Tarascon (Provence-Alpes-Côte d'Azur, France).

Plus de 16 ans d'expérience en SEO depuis 2008/2009. Master 2 en Management de Projets Informatiques (ESIEE-IT). Linux depuis 2000. Intervenant WordCamp Paris 2015 et WordCamp Bordeaux 2017.

Kōeki Agency est certifiée **Qualiopi**, **CII**, **France Num**, et accompagne les organismes de formation, CCI, PME industrielles et plateformes médicales sur leurs stratégies SEO et IA.

**Spécialités** : formation IA appliquée (CCI, BIP Info Pro, Structa Industries, Alfie Formation), SEO YMYL/E-E-A-T pour plateformes santé (Hospitalidée), prospection outbound B2B éthique, automatisation marketing via Claude Code et MCP.

**Projets en cours** :
- **Kōcori SaaS** — dashboard SEO français avec orchestration HubSpot + ClickUp + Gmail via MCP
- **Archipel SSG** — générateur de sites statiques PHP pour PBN/money sites
- **Boostacademy.ai** — catalogue de formations IA (build in public)
- **Livre "0 Clic"** — l'impact de l'IA sur le trafic web et le zero-click search

**Contact** : [hello@koeki.fr](mailto:hello@koeki.fr) | [LinkedIn](https://www.linkedin.com/in/consultant-seo-ia-automatisation) | [koeki.fr](https://koeki.fr)

---

## Pour qui c'est conçu

- **Agences SEO / IA** francophones qui accompagnent des clients B2B sur HubSpot/Lemlist
- **Organismes de formation Qualiopi** qui forment à l'IA appliquée au marketing B2B
- **Équipes commerciales et marketing en PME industrielle B2B** française
- **Consultants indépendants** en growth, RevOps, marketing B2B
- **Formateurs IA** qui cherchent du matériel pédagogique calibré pour leurs stagiaires

---

## Contribuer

Voir [CONTRIBUTING.md](./CONTRIBUTING.md). Contributions bienvenues, en particulier :
- Nouveaux playbooks pour autres outils B2B (Pipedrive, Brevo, ActiveCampaign)
- Skills pour secteurs B2B francophones spécifiques (santé, défense, aéronautique)
- Skills socratiques pures
- Traductions vers Québec, Belgique, Suisse, Afrique francophone

---

## License

MIT — voir [LICENSE](./LICENSE).

---

## Citations et inspirations

Ce repo s'inspire (sans copier) du travail des pionniers 2025-2026 :
- **Anthropic** — skill-creator officiel et standard Agent Skills
- **Tom Granot** — [hubspot-admin-skills](https://github.com/TomGranot/hubspot-admin-skills) pour la logique audit/plan/execute/maintain (32 skills HubSpot)
- **Lemlist** — [lemlist.com/claude-skills](https://www.lemlist.com/claude-skills) pour les playbooks B2B éprouvés sur 244K+ campagnes
- **Joseph Deville** — [GTMClaudSkills](https://github.com/josephdeville/GTMClaudSkills) pour l'approche GTM engineering

L'angle francophone industriel B2B, le pattern Coquille/Hub, le mode socratique et l'éthique cognitive explicite sont propres à Kōeki Agency.

---

**Made with ❤️ et 🤔 in Tarascon, Provence, France.**

*Une production [Kōeki Agency](https://koeki.fr) — par [Sébastien Grillot](https://www.linkedin.com/in/consultant-seo-ia-automatisation).*