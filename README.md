# Anime Craft World — PWA

Version navigateur + Progressive Web App du jeu **Anime Craft World** (voxel 3D, thèmes Naruto / Dragon Ball, biomes, multijoueur, pouvoirs).

## Contenu

- `index.html` — jeu complet
- `manifest.webmanifest` — installation sur écran d’accueil
- `sw.js` — cache offline de base
- `icon-192.png` / `icon-512.png` — icônes

## Lancer en local

Ouvre le dossier avec un serveur HTTP (obligatoire pour le Service Worker) :

```bash
npx serve .
# ou
python3 -m http.server 8080
```

Puis va sur `http://localhost:8080`.

## Publier avec GitHub (Pages) + Google

### 1. Créer le dépôt GitHub

1. Va sur [https://github.com/new](https://github.com/new)
2. Nom par ex. `anime-craft-world`
3. Public
4. **Ne coche pas** “Add a README” si tu uploades déjà les fichiers

### 2. Envoyer les fichiers

Sur ton PC, dans le dossier `anime-craft-pwa` :

```bash
git init
git add .
git commit -m "Anime Craft World PWA"
git branch -M main
git remote add origin https://github.com/TON_PSEUDO/anime-craft-world.git
git push -u origin main
```

(Remplace `TON_PSEUDO` par ton nom d’utilisateur GitHub.)

### 3. Activer GitHub Pages

1. Sur le dépôt → **Settings** → **Pages**
2. Source : **Deploy from a branch**
3. Branch : `main` / dossier `/ (root)`
4. Save

Après 1–2 minutes, le site est en ligne :

`https://TON_PSEUDO.github.io/anime-craft-world/`

### 4. Rendre le site installable (PWA)

- Ouvre le lien sur Chrome (PC ou Android)
- Menu ⋮ → **Installer l’application** / **Ajouter à l’écran d’accueil**
- Sur mobile, l’orientation est forcée en **paysage** (landscape) via le manifest + tentative de `screen.orientation.lock`

### 5. Être visible sur Google (référencement)

1. Crée un compte [Google Search Console](https://search.google.com/search-console)
2. Ajoute la propriété URL : `https://TON_PSEUDO.github.io/anime-craft-world/`
3. Vérifie la propriété (méthode HTML tag ou fichier — le plus simple est souvent le DNS ou le fichier HTML fourni)
4. Demande l’indexation de l’URL principale
5. Optionnel : ajoute un `sitemap.xml` simple :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://TON_PSEUDO.github.io/anime-craft-world/</loc>
    <changefreq>weekly</changefreq>
  </url>
</urlset>
```

Place-le à la racine du dépôt et indique son URL dans Search Console.

### 6. (Optionnel) Google Play / TWA

Pour une vraie app sur le Play Store à partir de cette PWA, tu peux utiliser **Trusted Web Activity (TWA)** avec Bubblewrap / PWABuilder :

- https://www.pwabuilder.com/
- Colle l’URL GitHub Pages → génère le projet Android → signe et publie sur Google Play (compte développeur ~25 $ une fois).

## Bouton Pouvoirs / Techniques

Un bouton **⚡ Pouvoirs** est ajouté en bas à droite (au-dessus de la hotbar).  
Il essaie d’ouvrir le menu Mods (où se trouvent les techniques / pouvoirs).  
Sinon un message t’indique d’utiliser le bouton Mods 🧩 du menu titre.

## Orientation mobile

- Le manifest demande `orientation: "landscape"`
- Au premier toucher / clic, le jeu tente `screen.orientation.lock("landscape")` (supporté surtout sur Android Chrome en mode installé / plein écran)

## Licence / crédits

Jeu fourni tel quel par l’auteur original. Cette version ajoute uniquement le packaging PWA, le verrouillage paysage et le bouton d’accès aux pouvoirs.
