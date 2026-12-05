# ORIENT'DUEL — version PWA hors connexion

## Important
Ce dossier contient une première version installable en PWA, pas un APK Android natif.
Pour installer une PWA, il faut l'ouvrir une première fois depuis une adresse HTTPS (avec Internet), puis utiliser « Installer l'application » / « Ajouter à l'écran d'accueil ». Après installation et chargement initial, le service worker met en cache l'application pour une utilisation hors connexion.

## Installation sur tablette Android
1. Publier le contenu de ce dossier sur un hébergement HTTPS (par exemple GitHub Pages ou un hébergement web de l'établissement).
2. Sur la tablette, ouvrir l'adresse HTTPS avec Chrome, laisser la page charger complètement.
3. Dans le menu Chrome, choisir « Installer l'application » ou « Ajouter à l'écran d'accueil ».
4. Lancer ORIENT'DUEL depuis son icône. Vérifier le mode avion avant la séance.
5. Dans Réglages, déverrouiller avec le PIN initial `1234`, puis changer le PIN et préparer les élèves/parcours.

## Données et sauvegardes
Les données sont stockées localement dans le navigateur (localStorage). Exporter régulièrement le fichier JSON depuis Réglages et le conserver ailleurs. Ne pas effacer les données du site/navigateur sans sauvegarde.

## Fonctions de cette version
- Tableau avec plusieurs défis visibles, saisie et enregistrement indépendant.
- Défis entre élèves d'une même ligue, pas de double affectation simultanée.
- Choix d'adversaires privilégiant les rencontres moins fréquentes.
- Promotion après le nombre de victoires défini (3 par défaut).
- Temps limite Argent 15 min, Or 18 min ; réponses d'abord, temps en cas d'égalité.
- 8 parcours par ligue, noms et distances modifiables.
- Classements, statistiques élèves, export/import JSON.

## Limites à connaître
C'est un prototype fonctionnel à valider sur la tablette et avec une séance réelle. Le choix du parcours d'un duel est commun aux deux élèves, avec historique de rotation individuel simplifié. Une application Android native (APK) demanderait une étape de compilation distincte.
