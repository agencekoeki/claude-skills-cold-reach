# _sources/playbooks/ — Sources matière première des playbooks

> Ce dossier contient les sources matière première produites en amont du repo. CC les utilise en mode ADAPTATION pour produire les playbooks finaux dans `playbooks/{hubspot,lemlist}/`.

---

## Contenu

| Source | Playbook cible | Statut adaptation |
|---|---|---|
| `playbook-setup-crm-outreach.md` | `playbooks/hubspot/playbook-setup-crm-outreach.md` | 📝 À adapter au format _TEMPLATE-playbook.md |
| `playbook-setup-lemlist-outreach.md` | `playbooks/lemlist/playbook-setup-lemlist-outreach.md` | 📝 À adapter au format _TEMPLATE-playbook.md |
| `playbook-launch-first-campaign-hubspot.md` | `playbooks/hubspot/playbook-launch-first-campaign.md` | 📝 À adapter au format _TEMPLATE-playbook.md |

Les 11 autres playbooks (5 HubSpot + 6 Lemlist) n'ont pas de source et seront produits en mode PRODUCTION NATIVE par CC (cf. `agents/agent-playbook-writer.md`).

---

## Workflow CC pour ces sources

Pour chaque source dans ce dossier :

1. Lire la source intégralement
2. Lire `playbooks/_TEMPLATE-playbook.md`
3. Lire `shell/SHELL.md`
4. Identifier ce qui est à conserver / reformater / ajouter
5. Produire `playbooks/{outil}/{nom}.md` adapté au format template
6. Vérifier l'héritage Coquille (pas de redondance avec SHELL.md)
7. Ajouter mode socratique formalisé
8. Commit en branche `playbook/{nom}`

---

## Pourquoi ce dossier existe

Ces sources ont été produites en amont du repo (dans des conversations Claude.ai antérieures, ou pendant la session d'architecture). Elles sont :
- **Du contenu solide** (déjà validé éditorialement)
- **Pas du livrable final** (format non aligné sur `_TEMPLATE-playbook.md` du repo)
- **Une fois adaptées et commitées dans `playbooks/{outil}/`**, elles seront retirées de ce dossier (ou archivées)

---

**NB pour le push GitHub** : ce dossier `_sources/` peut rester public dans le repo. Il documente la genèse du repo et inspire les contributeurs qui voudraient produire d'autres playbooks. Pas confidentiel.
