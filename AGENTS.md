# Consignes pour WhatMatch-Tools

Lire [le workflow](docs/WORKFLOW.md), [les règles de confidentialité](docs/PRIVACY.md) et l’issue liée avant toute intervention. Vérifier le dépôt, la branche et le commit de départ. Consulter [la feuille de route](docs/ROADMAP.md) pour les décisions et les limites déjà documentées.

## Assistant de disponibilités AFT

- Les horaires indiquent à quelles heures un match peut commencer. Un champ vide reprend les horaires du tournoi selon le mécanisme de l’assistant. Une journée indisponible est marquée ❌. Le séparateur de créneaux est `/`.
- Préserver les profils locaux existants et la clé `aft-profiles-v1`. Une évolution du format doit prendre en charge les profils déjà enregistrés.
- L’utilisateur enregistre ses disponibilités via le bouton natif **Sauver**. Toute action de l’assistant sur le formulaire doit préserver cette étape manuelle.
- Respecter les restrictions d’édition du portail. Ouvrir le formulaire d’édition seulement quand l’AFT autorise explicitement la modification pour l’inscription concernée.
- Garder le style de l’AFT pour les commandes ajoutées à son interface. Le panneau de l’assistant suit la référence C2 décrite dans la feuille de route.
- Les exemplaires `.user.js` et `.txt` de la V1.3.0 archivée dans `tools/aft-disponibilites/` ont le même contenu. Pour une nouvelle version distribuée dans les deux formats, vérifier leur identité et la cohérence de `@version` avec le nom des fichiers.
- Relire les permissions et le périmètre d’exécution du userscript quand les métadonnées changent. Employer des profils et des données de test génériques.

Pour les modifications du script, vérifier la syntaxe JavaScript et adapter la recette au comportement touché. Consigner séparément les contrôles exécutés et les validations utilisateur.
