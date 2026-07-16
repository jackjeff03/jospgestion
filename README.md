# JOSP Gestion

Application React + Vite de gestion de stock et finances, prête pour Netlify.

## Lancer localement

```bash
npm install
npm run dev
```

## Vérifier la production

```bash
npm run build
npm run preview
```

## Déployer sur Netlify

### Depuis GitHub
1. Créez un dépôt GitHub et ajoutez les fichiers du projet.
2. Dans Netlify : Add new project > Import an existing project.
3. Choisissez le dépôt.
4. Build command : `npm run build`.
5. Publish directory : `dist`.
6. Cliquez sur Deploy.

### Déploiement manuel
1. Exécutez `npm install` puis `npm run build`.
2. Dans Netlify Drop, déposez uniquement le dossier `dist`.

## Données

Cette première version utilise le stockage local du navigateur (`localStorage`). Utilisez régulièrement le bouton **Sauvegarder** dans l'application pour exporter un fichier JSON. Le bouton **Restaurer** permet de réimporter ce fichier.
