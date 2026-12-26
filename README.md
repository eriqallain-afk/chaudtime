# Chaud Time

Un site de soirée coquine pour couples adultes, sur place ou à distance : visio, messages, voix, jeux, défis, surprises, souvenirs et musique.

- Tout tient dans `index.html` : aucun serveur ni compte. `heic.js` lit les photos iPhone ([heic-to](https://github.com/hoppergee/heic-to) 1.6.7, LGPL-3.0, non modifiée).
- Treize thèmes au choix, partagés par les deux personnes : classique noir, Noël, jour de l'An, Saint-Valentin (jeu « Premier rendez-vous » exclusif), anniversaire, Saint-Jean, Pâques, Sud, Italie, Grèce, Maroc, Cocon (respiration à deux et jeu « Prends soin de moi » exclusifs) et Le Salon Rouge (pacte, code des feux et jeu « À tes ordres » exclusifs).
- Réservé aux 18 ans et plus. Les jeux suivent toujours le niveau le plus doux des deux.

## Ajouter les images d'un thème

Dépose jusqu'à six images dans `images/<thème>/` : `accueil`, `soir`, `chambre`, `toast`, `cadeaux`, `lettre`. Une image absente est remplacée par un décor dessiné. Prompts et formats : `BRIEF_IMAGES.md`.

## Modifier un thème

Les couleurs sont au début du style, les textes dans `THEMES` au début du script.

## Mise en ligne

Settings → Pages → Deploy from a branch → choisir la branche, dossier `/ (root)`.

## Vie privée

Ne dépose ici aucune photo, conversation ou code secret : le dépôt est public. Pendant une soirée, les messages chiffrés passent par des relais publics gratuits ; la vidéo, les photos et les voix passent directement d'un appareil à l'autre.

## Avant une vraie mise en marché

- Remplacer les relais publics par un relais à soi, et ajouter un serveur TURN pour les réseaux qui bloquent le lien direct.
- Faire valider les conditions d'utilisation, la politique de confidentialité et la vérification de l'âge.
- Le site demande aux moteurs de recherche de ne pas l'indexer : retirer la balise `robots` au lancement.
