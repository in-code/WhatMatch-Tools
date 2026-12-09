# Feuille de route

La V1.3.0 constitue la base stable de l’Assistant de disponibilités AFT. Voir le [journal des versions](../CHANGELOG.md) pour sa recette et les fichiers archivés. Les numéros des versions futures sont indicatifs.

| Chantier | État | Périmètre et dépendances |
| --- | --- | --- |
| INIT-01 · Initialisation documentaire | Socle documenté | README, lien d’installation, consignes techniques, workflow, confidentialité, feuille de route et journal des versions. |
| INIT-02 · Import V1.3.0 | Intégré | Les versions `.user.js` et `.txt` anonymisées sont sur `main`. |
| UX-04 · Lien « Disponibilités » (V1.3.1) | Variante A validée | Utiliser la typographie et la couleur de l’AFT, avec une icône calendrier-horloge ou un équivalent compatible, sans fond ni bordure ajoutés. Placer le lien entre la catégorie et la date de rencontre. Conserver le fonctionnement de la V1.3.0. |
| FCT-05 · Enregistrement depuis le formulaire (V1.4.0) | À concevoir | Créer un profil local ou mettre à jour le profil courant à partir des créneaux affichés. Confirmer l’écrasement d’un profil existant. Arbitrer les jours répétés aux horaires différents, les jours absents et la représentation des horaires officiels. |
| UX-03 · Compacité du panneau C2 | À concevoir avec FCT-05 | Adapter le panneau au smartphone et intégrer la commande d’enregistrement des profils. |
| NAV-02 · Consultation après la fermeture de l’édition | Candidate V1.3.8 | Ouvrir la grille textuelle et proposer un lien distinct vers la présentation graphique native de l’AFT. La consultation a été observée avant la publication du tableau. Vérifier le parcours complet sur une inscription réelle. |
| NAV-03 · Vue graphique AFT | À étudier | Les blocs graphiques représentent des indisponibilités. Les créneaux du formulaire textuel indiquent les disponibilités. |
| PUB-01 · Ouverture du dépôt et distribution | Priorité après la V1.3.1 | Après la V1.3.1, préparer l’ouverture publique du dépôt. Vérifier la confidentialité de l’historique, les permissions et les conditions d’utilisation AFT. Préparer l’installation, la mise à jour, les GitHub Releases et le retour à une version stable. La bêta V1.4.1 et la diffusion stabilisée V1.5.0 restent des jalons indicatifs. |
| WM-01 · Présentation sur WhatMatch.be | À prévoir | Présenter les outils et ajouter une attribution discrète dans l’assistant, sans compte WhatMatch obligatoire. |

## Recettes à compléter

- Plusieurs inscriptions simultanées.
- Inscription réelle avec édition refusée par l’AFT (`canEdit=False`).
- Horaires différents pour les catégories adultes et jeunes.
- Tablette Android et autres couples navigateur et plateforme à évaluer.

## Référence de compatibilité Apple

La [V1.3.0 archivée](../tools/aft-disponibilites/aft-disponibilites-1.3.0.user.js) est la référence pour la configuration testée, Safari sur iPad Pro avec Stay sans compte Stay. Prévoir des recettes sur Apple ponctuellement, à l’occasion d’une évolution majeure. Les versions intermédiaires s’appuient sur cette référence.

## Référence visuelle

Le panneau de l’assistant suit la [référence C2 dans Figma](https://www.figma.com/design/cjhj199PkkI6wmdAPgCv5M?node-id=5-359). Les commandes affichées directement dans l’interface AFT s’appuient sur le style natif du portail.
