# Maths Libre

Site gratuit et open source pour apprendre les mathématiques de façon progressive, du L1 au Master.
Il combine des cours et exercices corrigés écrits par la communauté avec une sélection de ressources libres.

- Premier parcours : **algèbre linéaire**
- Langue : français
- Pensé pour être **léger** et lisible sur mobile (connexion limitée)

## Contenu du dépôt

```
maths-libre/
├── _quarto.yml            configuration du site
├── index.qmd              page d'accueil
├── algebre-lineaire/      chapitres (un fichier .qmd par chapitre)
├── notebooks/             notebooks Python téléchargeables
├── ressources/            ressources externes gratuites, triées
├── modele/                modèle de fiche de cours
├── glossaire.qmd, formules.qmd, contribuer.qmd, a-propos.qmd
└── .github/               modèles d'issues, PR et déploiement automatique
```

## Installation (Linux)

1. Installer Quarto : télécharger le `.deb` sur <https://quarto.org>, puis `sudo dpkg -i quarto-*.deb`
2. Installer les dépendances Python : `pip install -r requirements.txt`
3. (PDF) `quarto install tinytex`
4. Prévisualiser : `quarto preview`
5. Construire : `quarto render`

## Déploiement

Le site est publié sur GitHub Pages à chaque `push` sur `main` (voir `.github/workflows/publish.yml`).
Il faut activer GitHub Pages sur la branche `gh-pages` dans les réglages du dépôt (Settings, puis Pages).

## Contribuer

Lis [CONTRIBUTING.md](CONTRIBUTING.md). Les tâches pour débutants portent l'étiquette `good first issue`.

## Licences

- Contenus (cours, exercices, textes) : **CC BY-SA 4.0**, voir [LICENSE-CONTENT.md](LICENSE-CONTENT.md)
- Code (scripts, notebooks, configuration) : **MIT**, voir [LICENSE](LICENSE)
