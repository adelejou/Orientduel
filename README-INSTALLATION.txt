# ORIENT'DUEL — version PWA hors connexion

## Mise à jour
Cette version ajoute la gestion de plusieurs classes indépendantes. Lors de la première ouverture après la mise à jour, les données déjà présentes sont reprises automatiquement dans une classe nommée « Classe 1 ». Ne videz pas les données du navigateur et ne désinstallez pas l'application pour effectuer cette mise à jour.

## Installation sur tablette Android
1. Publier les fichiers de ce dossier à la racine du dépôt GitHub Pages.
2. Sur la tablette, ouvrir l'adresse HTTPS de l'application avec Chrome et laisser la page se recharger.
3. Si l'ancienne version reste affichée, fermer puis rouvrir l'application. Le cache de l'application a été renouvelé.
4. Lancer ORIENT'DUEL depuis son icône. Vérifier le mode avion avant la séance.

## Classes et données
- Le sélecteur en haut permet de passer d'une classe à l'autre.
- Chaque classe possède ses propres élèves, défis en attente, résultats, classements, statistiques, parcours et historique.
- Pour créer ou renommer une classe : ouvrir Réglages, saisir le PIN enseignant, puis utiliser les boutons de gestion des classes.
- L'export JSON depuis Réglages concerne la classe actuellement sélectionnée. Donner un nom différent à chaque fichier de sauvegarde.
- Ne pas effacer les données du site/navigateur sans avoir exporté les sauvegardes.

## Parcours et sens de course
- Chaque duel utilise un parcours commun aux deux élèves, mais dans des sens opposés.
- Les défis simultanés d'une même ligue reçoivent des parcours différents (jusqu'au nombre de parcours disponibles, soit huit).
- Pour chaque parcours, l'enseignant peut modifier le nom, la distance et l'ordre des balises. Exemple : `1, 2, 4, 6`. Le second élève voit automatiquement l'ordre inverse : `6 → 4 → 2 → 1`.
- Le système essaie aussi d'éviter qu'un élève retrouve trop rapidement un parcours déjà utilisé.

## Fonctions conservées
- Défis entre élèves d'une même classe et d'une même ligue ; un élève ne peut pas être affecté à deux défis en attente.
- Choix d'adversaires privilégiant les rencontres moins fréquentes et l'équilibre du nombre de duels.
- Promotion après le nombre de victoires défini (3 par défaut).
- Temps limite Argent 15 min, Or 18 min ; réponses d'abord, temps en cas d'égalité.
- Classements, statistiques élèves, export/import JSON.
- Fonctionnement hors connexion après chargement initial sur HTTPS.

## Important
Il s'agit d'une application web installable (PWA), pas d'un APK Android natif. La mise à jour doit être testée sur la tablette avant une séance réelle.
