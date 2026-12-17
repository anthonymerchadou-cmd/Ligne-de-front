# Ligne de front

Jeu de conquête de territoire dans le navigateur (mobile et PC), façon OpenFront.
Cartes : monde (globe avec pôles), Europe, France, départements, continents, îles.

## Déployer sur GitHub Pages

1. Créez un dépôt GitHub (ex. `ligne-de-front`).
2. Envoyez-y tout le contenu de ce dossier (y compris `.nojekyll` et `.github`).
3. Dépôt > Settings > Pages > Source : **GitHub Actions**.
4. Le workflow publie le site : `https://<votre-pseudo>.github.io/ligne-de-front/`.

Sans Actions : Source « Deploy from a branch », branche `main`, dossier `/ (root)`.

## Test en local

    python3 -m http.server 8000

puis ouvrez http://localhost:8000 (les cartes `m-*.json` doivent être servies en HTTP, pas via file://).

## Fichiers

- `index.html` : le jeu complet (HTML/CSS/JS, WebGL2)
- `m-*.json` : données des cartes
