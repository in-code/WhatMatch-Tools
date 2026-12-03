# Feuille de route

La V1.3.0 constitue la base stable de l’Assistant de disponibilités AFT. Voir le [journal des versions](../CHANGELOG.md) pour sa recette et les fichiers archivés. Les numéros des versions futures sont indicatifs.

| Chantier | État | Périmètre et dépendances |
| --- | --- | --- |
| INIT-01 · Initialisation documentaire | Socle documenté | README, lien d’installation, consignes techniques, workflow, confidentialité, feuille de route et journal des versions. |
| INIT-02 · Import V1.3.0 | Intégré | Les versions `.user.js` et `.txt` anonymisées sont sur `main`. |
| UX-04 · Lien « Disponibilités » (V1.3.1) | Variante A validée | Utiliser la typographie et la couleur de l’AFT, avec une icône calendrier-horloge ou un équivalent compatible, sans fond ni bordure ajoutés. Placer le lien entre la catégorie et la date de rencontre. Conserver le fonctionnement de la V1.3.0. |
| FCT-05 · Enregistrement depuis le formulaire (V1.4.0) | À concevoir | Créer un profil local ou mettre à jour le profil courant à partir des créneaux affichés. Confirmer l’écrasement d’un profil existant. Arbitrer les jours répétés aux horaires différents, les jours absents et la représentation des horaires officiels. |
| UX-03 · Compacité du panneau C2 | À concevoir avec FCT-05 | Adapter le panneau au smartphone et intégrer la commande d’enregistrement des profils. |
| NAV-02 · Consultation après le début du tournoi | À étudier | Observer l’interface AFT sur une inscription réelle avant de concevoir le parcours. |
| NAV-03 · Vue graphique AFT | À étudier | Les blocs graphiques représentent des indisponibilités. Les créneaux du formulaire textuel indiquent les disponibilités. |
| PUB-01 · Distribution | À préparer | Vérifier les permissions, la confidentialité et les conditions d’utilisation AFT. Valider la licence MIT déjà présente dans le dépôt comme choix de diffusion, l’installation, la mise à jour, les GitHub Releases et le retour à une version stable. V1.4.1 envisagée pour la bêta publique et V1.5.0 pour la diffusion stabilisée. |
| WM-01 · Présentation sur WhatMatch.be | À prévoir | Présenter les outils et ajouter une attribution discrète dans l’assistant, sans compte WhatMatch obligatoire. |

## Recettes à compléter

- Plusieurs inscriptions simultanées.
- Inscription réelle avec édition refusée par l’AFT (`canEdit=False`).
- Horaires différents pour les catégories adultes et jeunes.
- Tablette Android et autres couples navigateur et plateforme à évaluer.

## Référence visuelle

Le panneau de l’assistant suit la [référence C2 dans Figma](https://www.figma.com/design/cjhj199PkkI6wmdAPgCv5M?node-id=5-359). Les commandes affichées directement dans l’interface AFT s’appuient sur le style natif du portail.
