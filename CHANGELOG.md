# Journal des versions

## V1.3.8 — Candidate

- Depuis **Mes inscriptions**, **Disponibilités** ouvre directement la grille textuelle, en lecture seule quand l’AFT ferme l’édition. Le lien **Présentation graphique** ouvre la vue native du portail pour la même inscription. Les deux liens sont alignés et la vue graphique est signalée par une icône à barres. [NAV-02](https://github.com/in-code/WhatMatch-Tools/issues/14)
- Dans la grille textuelle verrouillée, l’assistant conserve la copie de la grille et retire ses commandes de modification.

## V1.3.3 — Version de validation

- Vérification du parcours de mise à jour Violentmonkey avec l’adresse habituelle du script et le stockage des profils existants. [PUB-01](https://github.com/in-code/WhatMatch-Tools/issues/10)

## V1.3.2 — Version stable

- Déclare l’adresse du fichier stable comme source de mise à jour pour Violentmonkey. [PUB-01](https://github.com/in-code/WhatMatch-Tools/issues/10)

## V1.3.1 — Version stable

- Sur les cartes de **Mes inscriptions**, « Disponibilités » adopte le style des liens AFT et une icône calendrier-horloge. Le lien se place entre la catégorie et la date de rencontre. [UX-04](https://github.com/in-code/WhatMatch-Tools/issues/7)
- Le panneau de l’assistant indique discrètement qu’il s’agit d’un outil gratuit proposé par WhatMatch.be.

La version fonctionne sous Firefox sur PC Windows et sur Android. Le téléchargement de l’archive ZIP a aussi été vérifié sur Android. [Recette V1.3.1](https://github.com/in-code/WhatMatch-Tools/pull/8)

## V1.3.0 — Base stable importée le 3 décembre 2026

- Assistant de profils horaires avec application à la grille AFT, gestion des créneaux multiples et des journées indisponibles, ajustement par pas de 30 minutes et copie de la grille.
- Accès au formulaire de disponibilités depuis les cartes d’inscription et adaptation de l’interface à la largeur de l’écran.
- Deux noms de profils par défaut remplacés par **Profil A** et **Profil B** lors de l’import. Les deux fichiers archivés ont le même contenu. [PR d’import](https://github.com/in-code/WhatMatch-Tools/pull/2)

### Validation

| Environnement | Résultat consigné |
| --- | --- |
| Firefox sous Windows | Recette utilisateur 20/20 sur la V1.3.0 d’origine |
| Firefox sur smartphone Android | Recette utilisateur 20/20 sur la V1.3.0 d’origine |
| Chrome sous Windows | Fonctionnement confirmé par l’utilisateur |
| Safari sur iPad Pro avec Stay, sans compte Stay | Fonctionnement et bouton d’accès rapide confirmés par l’utilisateur. Configuration Apple de référence. |

Le contrôle de syntaxe JavaScript et la comparaison des fichiers archivés ont été effectués à l’import. La V1.2.8 constitue la version de repli historique. Les scénarios restant à valider figurent dans la [feuille de route](docs/ROADMAP.md).
