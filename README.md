# Règles du géomètre

Mémo hors connexion des règles et cours du géomètre-topographe (BTS MGTMN).

Site statique hébergé avec GitHub Pages : `index.html` contient toute l'application.
`sw.js` la garde en cache pour un usage hors connexion, `manifest.webmanifest` et `icons/`
permettent de l'installer sur l'écran d'accueil du téléphone.

## Mettre à jour
1. Remplacer `index.html` par la nouvelle version.
2. Dans `sw.js`, changer la ligne `const VERSION = '...'` (par exemple la date du jour).
3. Valider (commit). Le téléphone propose « Nouvelle version disponible » à l'ouverture suivante.
