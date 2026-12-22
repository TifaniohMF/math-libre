# Maths & Informatique — Tifanioh Randrianoelina

Site personnel de mathématiques et d'informatique : articles, projets et notes, en français avec une page d'accueil en anglais. Construit avec [Quarto](https://quarto.org), mode clair et sombre.

## Contenu du dépôt

```
portfolio-academic/
├── _quarto.yml            configuration (navigation, thèmes, flux RSS)
├── styles.scss            couleurs et mise en page
├── index.qmd              accueil avec les derniers articles
├── articles.qmd           liste des articles, filtrable par catégorie
├── projets.qmd            projets open source
├── about.qmd              à propos
├── contact.qmd            contact
├── posts/                 un dossier par article
│   └── AAAA-MM-JJ-titre/index.qmd
├── en/                    page d'accueil en anglais
└── .github/workflows/     publication automatique sur GitHub Pages
```

## Ajouter un article

1. Créez un dossier `posts/AAAA-MM-JJ-titre-court/`.
2. Ajoutez-y un fichier `index.qmd` avec ce modèle :

```yaml
---
title: "Titre de l'article"
description: "Une phrase de résumé."
author: "Tifanioh Randrianoelina"
date: "AAAA-MM-JJ"
categories: [Algèbre linéaire, Débutant]
---
```

3. Rédigez l'article en Markdown. Les formules s'écrivent en LaTeX : `$...$` en ligne, `$$...$$` en bloc.
4. Vérifiez avec `quarto preview`, puis poussez sur `main`.

Les catégories utilisées jusqu'ici : *Algèbre linéaire*, *Optimisation*, *Probabilités*, *Informatique*. Niveaux : *Débutant*, *Intermédiaire*, *Avancé*.

## Installation locale (Linux)

1. Installer Quarto : télécharger le `.deb` sur <https://quarto.org>, puis `sudo dpkg -i quarto-*.deb`
2. Prévisualiser : `quarto preview`
3. Construire : `quarto render`

## Publication

Le workflow `.github/workflows/publish.yml` construit le site et le publie sur GitHub Pages à chaque push sur `main`. Le flux RSS des articles est généré dans `articles.xml`.

## Licences

- Contenus (articles, textes) : **CC BY-SA 4.0**
- Code (configuration, styles, workflow) : **MIT**
