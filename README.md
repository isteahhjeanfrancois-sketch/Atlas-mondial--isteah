# Atlas Mondial Interactif 🌍

Projet réalisé dans le cadre du cours **LOG3500 – Conception et programmation de sites Web I**
(ISTEAH, Été 2026) — *Devoir 2 : Applications Web Asynchrones & API*.

## Description

Application web permettant à l'utilisateur de rechercher un pays par son nom et
d'obtenir dynamiquement sa carte d'identité (drapeau, capitale, population, région,
monnaie et langues) grâce à l'API **REST Countries (v3.1)**.

## Fonctionnalités

- Recherche d'un pays via un formulaire accessible
- Appel asynchrone à l'API REST Countries avec `fetch()` (`async/await` + `try/catch`)
- Indicateur de chargement pendant la requête réseau
- Gestion des erreurs :
  - Aucun résultat trouvé (404 / tableau vide)
  - Connexion réseau impossible
- Accessibilité (a11y) :
  - `aria-invalid` sur le champ de recherche en cas d'erreur
  - Message d'erreur relié via `aria-describedby`
  - Réinitialisation automatique de l'état d'erreur
- Design responsive (Flexbox + CSS Grid + Media Queries)
- Sécurité DOM : utilisation exclusive de `textContent` (aucun `innerHTML`)

## Structure du projet

```
├── index.html
├── css/
│   └── style.css
├── js/
│   └── app.js
└── README.md
```

## Technologies utilisées

- HTML5 sémantique
- CSS3 (Flexbox, Grid, Media Queries)
- JavaScript (ES6+, Fetch API)
- [REST Countries API v3.1](https://restcountries.com/v3.1/name/{nom_du_pays})

## Auteur

Jean François — Étudiant, ISTEAH, programme INF3500/TIC400

## Conformité W3C

Le code HTML et CSS a été validé via :
- https://validator.w3.org/
- https://jigsaw.w3.org/css-validator/

Un rapport PDF détaillant les erreurs initiales et les captures de conformité finale
est joint à la remise Moodle.
