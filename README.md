# Saad Coding — Portfolio personnel

Site vitrine statique de **Saad Essfali**, développeur backend et administrateur systèmes et réseaux, hébergé avec GitHub Pages.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.3-7952B3?logo=bootstrap&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white)

## Accès au site

- GitHub Pages : [https://saadessfali.github.io/Personal/](https://saadessfali.github.io/Personal/)
- Le fichier `CNAME` associe le site au domaine personnalisé `saad-coding.pro` : GitHub Pages redirige donc les adresses `saadessfali.github.io` vers ce domaine.

La page principale se trouve dans le dossier `Personal/` (il n'y a pas de `index.html` à la racine du dépôt).

## Contenu du site

- **En-tête** : nom (« Saad Coding »), accroche « backend developer, network and system administrator », navigation (Home, About) et lien Instagram.
- **À propos** : photo et présentation du parcours (réseaux, administration système, Linux, Docker, programmation).
- **Compétences** : barres de progression animées (C, C++, Java/JEE, Python, C#, HTML, CSS, SQL).
- **Centres d'intérêt** : réseaux, administration système, développement, systèmes d'exploitation, Docker, Linux, bases de données, développement logiciel.
- Mise en page responsive avec menu mobile.

## Stack technique

- HTML5, CSS3, JavaScript (vanilla)
- Template [Personal](https://bootstrapmade.com/personal-free-resume-bootstrap-template/) de BootstrapMade, basé sur **Bootstrap 5.3.3**
- Bibliothèques front embarquées dans `assets/vendor/` : Bootstrap Icons, Boxicons, Remix Icon, GLightbox, Isotope, Swiper, PureCounter, Waypoints
- Polices Google Fonts (Open Sans, Raleway, Poppins) et Font Awesome via CDN
- Hébergement : GitHub Pages

## Arborescence

```
SaadEssfali.github.io/
├── CNAME                       # Domaine personnalisé (saad-coding.pro)
└── Personal/
    ├── index.html              # Page principale (header + section About)
    ├── portfolio-details.html  # Page de détail issue du template
    ├── forms/contact.php       # Script de contact du template (non configuré)
    └── assets/
        ├── css/style.css
        ├── js/main.js          # Navigation, animations, barres de compétences
        ├── img/                # Photo de profil, fond, favicons, images du template
        └── vendor/             # Bibliothèques tierces
```

## Lancer en local

Aucune étape de build : ce sont des fichiers statiques.

```bash
git clone https://github.com/SaadEssfali/SaadEssfali.github.io.git
cd SaadEssfali.github.io/Personal
python3 -m http.server 8000     # puis ouvrir http://localhost:8000
```

Ouvrir directement `Personal/index.html` dans un navigateur fonctionne aussi.

## Pistes d'amélioration

- Ajouter un `index.html` à la racine (ou une redirection vers `Personal/`)
- Ajouter une section projets avec liens vers les dépôts GitHub
- Ajouter un moyen de contact (le formulaire PHP du template ne fonctionne pas sur GitHub Pages)
- Retirer les images et pages inutilisées du template (portfolio, témoignages)

## Crédits

Template « Personal » par [BootstrapMade](https://bootstrapmade.com/) — [licence](https://bootstrapmade.com/license/).

## Auteur

**Saad Essfali** — [github.com/SaadEssfali](https://github.com/SaadEssfali)
