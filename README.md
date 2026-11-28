# 🏎️ KLN Car — Location de voitures de luxe

Site vitrine d'une agence fictive de location de voitures haut de gamme, réalisé seul par **Kylian Oulmou** (étudiant en BTS SIO option SLAM).

**Voir le site en ligne :** https://kylian-olm.github.io/klnforreal/

## Pages

| Page | Contenu |
|---|---|
| `index.html` | Accueil : présentation et carrousel des véhicules phares |
| `html/voitures.html` | Catalogue avec filtres (marque, catégorie, prix max), vue grille ou liste |
| `html/detail.html`, `html/detail2.html` | Fiches véhicules (Porsche Spyder, Audi RS3) : galerie, tarifs, caractéristiques, réservation |
| `html/contact.html` | Formulaire de contact, informations pratiques, FAQ |
| `html/connexion.html`, `html/inscription.html` | Connexion et création de compte (simulées) |

## Technologies

HTML5, CSS3, Bootstrap 5, Bootstrap Icons, Font Awesome, JavaScript.

## Lancer le site

Ouvrez `index.html` dans un navigateur, ou avec VS Code : extension **Live Server** → clic droit sur `index.html` → *Open with Live Server*.

## Organisation

```
index.html      Page d'accueil
html/           Autres pages
css/            Styles de chaque page
images/         Photos des véhicules
```

Chaque `git push` sur `main` met le site en ligne automatiquement (branche `gh-pages`, voir `.github/workflows/deploy.yml`).
