# Ma semaine de repas : mise en ligne

## Mettre l'application en ligne (GitHub Pages, gratuit)

1. Crée un compte gratuit sur https://github.com
2. Clique sur « New repository », donne-lui un nom (par exemple `repas`), coche « Public », puis « Create repository ».
3. Clique sur « uploading an existing file » et glisse **tous les fichiers de ce dossier** (pas le dossier lui-même). Clique sur « Commit changes ».
4. Va dans **Settings → Pages**. Sous « Branch », choisis `main` et `/ (root)`, puis « Save ».
5. Après une ou deux minutes, ton adresse s'affiche en haut de la page, du type `https://ton-pseudo.github.io/repas/`.

## L'installer sur le téléphone

- **iPhone** : ouvre l'adresse dans Safari, bouton Partager, puis « Sur l'écran d'accueil ».
- **Android** : ouvre l'adresse dans Chrome, menu ⋮, puis « Installer l'application » ou « Ajouter à l'écran d'accueil ».

Une fois ouverte une première fois, l'application fonctionne aussi hors connexion.

## Mettre à jour les recettes

Le plus simple : dans l'app, onglet Recettes, bouton « Importer un fichier Excel ».

## Bon à savoir

- Les données (planning, cases cochées, recettes importées) sont enregistrées **sur chaque appareil séparément** : le téléphone et l'ordinateur ne se synchronisent pas.
- Si tu modifies les fichiers du site, augmente le numéro de `repas-v5` (par exemple en `repas-v6`) dans `sw.js` pour que les téléphones récupèrent la nouvelle version.
