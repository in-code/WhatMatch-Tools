# Workflow de WhatMatch-Tools

GitHub conserve les décisions, les changements et les preuves de validation. L’issue définit le périmètre et les critères d’acceptation. Le responsable du projet arbitre et valide. Les [consignes techniques](../AGENTS.md) et les [règles de confidentialité](PRIVACY.md) complètent ce workflow.

## Implémenter

1. Vérifier l’issue, les travaux existants et l’état de la branche cible. Définir les fichiers concernés et les contrôles adaptés au changement.
2. Travailler sur une branche dédiée. Relire le diff et vérifier les liens pour une modification documentaire. Pour le script, vérifier aussi la syntaxe et les scénarios touchés.
3. Ouvrir une PR brouillon liée à l’issue. Indiquer le commit testé, les contrôles exécutés, leurs résultats et la recette qui reste à faire.

Une modification documentaire se contrôle par lecture du diff et des liens. Une modification touchant les profils, les permissions ou le formulaire AFT demande une recette ciblée sur les environnements concernés. Si le périmètre évolue ou si une règle entre en conflit avec le changement, soumettre le point au responsable avant de poursuivre sur cet aspect.

## Fusionner

Le responsable valide la fusion après revue du diff et des résultats sur le dernier commit de la PR. Si la recette utilisateur est requise, en consigner le résultat sur ce commit. Après fusion, vérifier le résultat sur `main` et consigner le résultat dans l’issue liée.

## Publier

La publication ou l’ouverture du dépôt à un public plus large fait l’objet d’une décision distincte. Préparer les artefacts versionnés, la vérification des données et permissions, les instructions d’installation et de mise à jour, ainsi que l’accès à une version stable de repli. Après publication, vérifier les liens et le parcours d’installation prévu.

### Fichier d’installation

Le lien du README pointe vers `tools/aft-disponibilites/whatmatch-tools.user.js`. Ce fichier contient la dernière version stable validée pour la diffusion.

Pour chaque nouvelle version stable, préparer dans le même changement les archives versionnées `.user.js` et `.txt`, l’entrée du journal des versions et la copie du `.user.js` vers `whatmatch-tools.user.js`. Vérifier que les trois fichiers ont le même contenu et que `@version` correspond au numéro des archives. Le fichier d’installation conserve son nom d’une version à l’autre.

Dans Violentmonkey, `@downloadURL` désigne [l’adresse publique permanente du fichier d’installation](https://raw.githubusercontent.com/in-code/WhatMatch-Tools/main/tools/aft-disponibilites/whatmatch-tools.user.js). Les archives et le fichier stable d’une même version portent cette adresse. Pour que Violentmonkey détecte une nouvelle version, augmenter `@version` dans le fichier stable. Vérifier la détection et la conservation des profils lors de la mise en place de ce parcours.

Après intégration, vérifier sur la branche de distribution que le lien du README mène au fichier attendu et que celui-ci correspond à l’archive validée. Pour un retour arrière autorisé, rétablir le contenu du fichier d’installation à partir de l’archive stable choisie et consigner la version rétablie. Le remplacement du fichier stable par une version antérieure ne rétrograde pas automatiquement les copies déjà installées. Pour revenir en arrière sur un appareil, réinstaller manuellement l’archive choisie par-dessus le script existant.
