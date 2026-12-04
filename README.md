# WhatMatch-Tools

Outils pratiques autour de [WhatMatch](https://whatmatch.be/) pour faciliter les encodages liés aux compétitions de tennis.

## Assistant de disponibilités AFT

Ce script utilisateur facilite l’encodage des disponibilités dans l’espace **Mes inscriptions** du portail [AFT](https://tennis.tppwb.be/). Il permet de réutiliser ses horaires d’un tournoi à l’autre et de gérer plusieurs profils sur le même appareil.

- Enregistrer et appliquer une grille d’horaires par profil.
- Ajuster un créneau par pas de 30 minutes.
- Indiquer explicitement qu’une journée est indisponible.
- Copier une grille de disponibilités.
- Accéder directement à **Encoder autres disponibilités** depuis **Mes inscriptions**.

Les horaires indiquent les heures auxquelles une rencontre peut commencer. Dans un profil, un champ vide reprend les horaires par défaut du tournoi. Une journée marquée ❌ indique que le joueur est indisponible.

### Installation et utilisation

[WatchMatch Tools — dernière version stable](https://raw.githubusercontent.com/in-code/WhatMatch-Tools/main/tools/aft-disponibilites/whatmatch-tools.user.js)

1. Installer l’extension **Violentmonkey** dans votre navigateur.
2. Dans Violentmonkey, choisir **Installer depuis une URL** et coller l’adresse du lien ci-dessus. Pour une installation depuis un fichier, télécharger le `.user.js` depuis sa [page GitHub](tools/aft-disponibilites/whatmatch-tools.user.js).
3. Dans **Mes inscriptions**, ouvrir l’inscription concernée, puis **Encoder autres disponibilités**.
4. Choisir un profil, appliquer sa grille et vérifier les créneaux.
5. Cliquer sur **Sauver** dans le portail AFT pour enregistrer les disponibilités.

Les profils sont stockés localement dans Violentmonkey. La sauvegarde des disponibilités dans le portail AFT se fait manuellement.

### Mises à jour dans Violentmonkey

Si vous aviez installé le script depuis un ZIP ou par collage, utilisez **Installer depuis une URL** avec le lien de téléchargement ci-dessus en gardant la copie existante. Vos profils sont stockés localement. Violentmonkey peut ensuite rechercher les nouvelles versions à cette adresse selon ses réglages. L’adresse de la page GitHub du fichier contient `/blob/` et sert à consulter le code dans GitHub.

### Compatibilité

L’assistant fonctionne avec **Firefox et Chrome sous Windows**, ainsi qu’avec **Firefox sur smartphone Android**. La compatibilité avec d’autres navigateurs et plateformes reste à évaluer.

Sur **iPad Pro**, la configuration de référence est **Safari avec Stay, sans compte Stay**, avec la [V1.3.0 archivée](tools/aft-disponibilites/aft-disponibilites-1.3.0.user.js). L’accès rapide aux disponibilités a été vérifié dans cette configuration.

## À propos du projet

L’Assistant de disponibilités AFT est un outil gratuit et indépendant, proposé par WhatMatch.be. Il s’agit d’un outil non officiel. Son utilisation ne nécessite pas de compte WhatMatch.

WhatMatch-Tools est un projet initié et dirigé par Jean-François Wils, développé et maintenu par Incode.be avec l’assistance de ChatGPT (OpenAI).

## Licence

Le projet est sous [licence MIT](LICENSE). Une [traduction française](LICENSE.fr.md) accompagne le texte original anglais.
