# Breizh Farm Manager

Jeu de gestion agricole en temps réel sur la carte de la Bretagne, pour Android, sans réseau.

## Récupérer l'APK

À chaque modification du jeu, GitHub compile tout seul l'application (onglet **Actions**, environ 5 minutes).
L'APK apparaît ensuite dans **Releases** : télécharge `BreizhFarm.apk` sur ton téléphone et installe-le.

## Mise à jour automatique

L'appli démarre par un petit lanceur (`www/index.html`). À chaque ouverture, il regarde si `www/game.html` a une version plus récente sur GitHub
(balise `<meta name="bf-version" content="…">`, un nombre qui doit augmenter à chaque version). Si oui, il la télécharge et propose de redémarrer.
Sans réseau, la dernière version téléchargée est utilisée. **Le dépôt doit être public** pour que l'appli puisse lire le fichier.

## Modifier le jeu

Tout le jeu est dans `www/game.html`. Augmente `bf-version`, puis valide (commit) : les applis installées récupèrent la nouveauté toute seules,
et un nouvel APK est aussi compilé dans Releases.
L'APK est toujours signé avec la même clé, donc il s'installe par-dessus l'ancien et ta partie est conservée.
