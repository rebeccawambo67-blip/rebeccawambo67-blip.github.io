# Portfolio — Mickaëlla Rebecca CHIEMGNE WAMBO
Étudiante en informatique de gestion — Institut des Sciences de Gestion

Template minimaliste, responsive, avec mode clair/sombre. Aucune dépendance : du HTML, du CSS et un peu de JavaScript.

## Contenu

```
portfolio/
├── index.html        # Page unique (accueil, à propos, projets, compétences, parcours, contact)
├── css/style.css     # Styles et variables de couleurs
├── js/main.js        # Thème sombre, animations au scroll
├── assets/           # Place ici ton CV (cv.pdf) et tes images
└── README.md
```

## Utilisation

1. Dézippe le dossier et ouvre `index.html` dans ton navigateur.
2. Remplace tous les textes entre crochets `[...]` par tes vraies informations (projets, langages, email, liens GitHub/LinkedIn).
3. Ajoute ton CV dans `assets/cv.pdf`.
4. Duplique un bloc `<article class="card">` pour chaque projet supplémentaire.
5. Supprime les blocs que tu ne peux pas encore remplir (par exemple l'expérience).

## Personnaliser

- **Couleurs** : modifie les variables en haut de `css/style.css` (`--accent`, `--bg`, `--fg`).
- **Largeur** : variable `--max`.
- **Sections** : supprime ou ajoute des `<section>` et mets à jour le menu dans le `<header>`.

## Publier gratuitement

- **GitHub Pages** : crée un dépôt `ton-pseudo.github.io`, envoie les fichiers, active Pages dans les réglages.
- **Netlify / Vercel** : glisse-dépose le dossier sur leur site.
