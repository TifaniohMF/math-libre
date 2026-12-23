# Maths Libre

**Apprends les mathématiques pas à pas, gratuitement, en français : du L1 au Master.**

Maths Libre est un site de cours **libre et open source**, né à Antananarivo (Madagascar). Chaque chapitre réunit un cours, des exemples, des exercices corrigés, une liste des erreurs fréquentes et un mini-projet en Python. Le site est **léger** : il est pensé pour être lu sur un téléphone, même avec une connexion limitée.

**Site : <https://tifaniohmf.github.io/math-libre>**

---

## Pour qui ?

- Étudiants de **L1 à M1** en mathématiques, informatique, physique ou économie qui veulent consolider leurs bases.
- Autodidactes qui préfèrent un parcours **progressif** à une pile de PDF.
- Enseignants et tuteurs qui cherchent des exercices corrigés qu'ils ont le droit de réutiliser (voir la [licence](#licences-et-citation)).

Tu n'as pas besoin de savoir programmer pour suivre les cours. Le code Python est un **plus** qui aide à comprendre : tu peux le sauter dans un premier temps.

## Ce que tu trouveras

Le premier parcours est l'**algèbre linéaire**. D'autres suivront (analyse, probabilités, optimisation).

| Niveau | Chapitre | État |
|---|---|---|
| L1 | 1. Systèmes linéaires et pivot de Gauss | Disponible |
| L1 | 2. Calcul matriciel | Disponible |
| L1 | 3. Espaces vectoriels | Disponible |
| L1 | 4. Bases et dimension | Disponible |
| L1 | 5. Applications linéaires | Disponible |
| L1 | 6. Déterminants | À venir |
| L2 | 7. Valeurs propres et diagonalisation | À venir |
| L2 | 8. Espaces euclidiens | À venir |
| L2 | 9. Théorème spectral | À venir |
| L3 à M1 | 10. Trigonalisation et réduction de Jordan | À venir |
| L3 à M1 | 11. SVD et moindres carrés | À venir |
| L3 à M1 | 12. Algèbre linéaire numérique | À venir |

Le site contient aussi un **glossaire** français et anglais, une page de **formules** imprimable, et une sélection commentée de **ressources gratuites** (cours, vidéos, exercices) pour aller plus loin.

## Comment bien travailler un chapitre

1. **Lis les objectifs** en haut de la page : ils disent ce que tu dois savoir faire à la fin.
2. **Lis le cours** avec un papier et un stylo. Refais l'exemple résolu sans regarder.
3. **Cherche chaque exercice** avant d'ouvrir le corrigé. Les corrigés sont cachés : touche « Corrigé » seulement quand tu as essayé.
4. **Lis « Erreurs fréquentes »** : ce sont les pièges qui coûtent le plus de points en examen.
5. **Fais le mini-projet Python** pour voir la notion fonctionner sur des exemples concrets.
6. **Complète** avec une ressource de la section « Pour aller plus loin ».

Compte environ 4 à 5 heures par chapitre. Avec 3 à 4 heures par semaine, un chapitre toutes les deux semaines est un bon rythme.

## Utiliser les notebooks Python

Les notebooks sont dans le dossier [`notebooks/`](notebooks/). Il y en a un par chapitre rédigé. Trois façons de les utiliser :

**1. En ligne, sans rien installer (Google Colab).** Il faut un compte Google et une connexion stable.

| Chapitre | Ouvrir dans Colab |
|---|---|
| 1. Pivot de Gauss | [Ouvrir](https://colab.research.google.com/github/TifaniohMF/math-libre/blob/main/notebooks/01_pivot_de_gauss.ipynb) |
| 2. Inverse d'une matrice | [Ouvrir](https://colab.research.google.com/github/TifaniohMF/math-libre/blob/main/notebooks/02_inverse_matrice.ipynb) |
| 3. Sous-espaces | [Ouvrir](https://colab.research.google.com/github/TifaniohMF/math-libre/blob/main/notebooks/03_sous_espaces.ipynb) |
| 4. Bases et dimension | [Ouvrir](https://colab.research.google.com/github/TifaniohMF/math-libre/blob/main/notebooks/04_bases_dimension.ipynb) |
| 5. Applications linéaires | [Ouvrir](https://colab.research.google.com/github/TifaniohMF/math-libre/blob/main/notebooks/05_applications_lineaires.ipynb) |

**2. Sur ton ordinateur (Linux, macOS, Windows).**

```bash
git clone --depth 1 https://github.com/TifaniohMF/math-libre.git
cd math-libre
python3 -m venv .venv && source .venv/bin/activate   # sous Windows : .venv\Scripts\activate
pip install numpy jupyter
jupyter notebook notebooks/
```

**3. Sur un téléphone Android avec Termux.** Jupyter est lourd à installer sur Termux. Le plus simple est de copier le code d'un chapitre dans un fichier `.py` :

```bash
pkg install python python-numpy
nano chapitre1.py          # colle le code Python de la page, enregistre
python chapitre1.py
```

## Lire avec peu de données ou hors ligne

- Les pages sont volontairement **légères** (peu d'images, pas de vidéo hébergée, objectif : moins de 150 Ko par page).
- **Imprimer en PDF :** dans ton navigateur, menu *Imprimer*, puis *Enregistrer au format PDF*. Pense à ouvrir les corrigés avant, si tu veux les garder.
- **Télécharger tout le contenu :** `git clone --depth 1 https://github.com/TifaniohMF/math-libre.git` récupère les sources (texte et notebooks) sans l'historique, donc en un téléchargement léger. Tu peux ensuite le partager par clé USB ou WhatsApp.
- Les **vidéos** recommandées sont des liens vers d'autres sites (YouTube, MIT OCW) : choisis la qualité la plus basse, ou télécharge-les depuis un wifi dans le respect des conditions d'utilisation du site.

## Questions fréquentes

**Quel est le niveau de départ ?** Le chapitre 1 ne demande que du calcul algébrique et un peu de logique (niveau terminale scientifique). Chaque chapitre indique ses prérequis sous le titre.

**Dois-je suivre les chapitres dans l'ordre ?** Oui pour l'algèbre linéaire : chaque chapitre s'appuie sur les précédents. Les prérequis sont indiqués en haut de chaque page.

**Les corrigés sont-ils fiables ?** Ils sont relus, mais une erreur est toujours possible. Si tu en trouves une, signale-la : voir [Contribuer](#contribuer).

**Puis-je utiliser ce contenu dans mon cours, mon blog, mon association ?** Oui, y compris dans un cadre commercial, à condition de citer la source et de partager vos adaptations sous la même licence (CC BY-SA 4.0).

**Je ne comprends pas un passage, que faire ?** Ouvre une *issue* sur GitHub en indiquant la page et le passage. Cela aide aussi les prochains lecteurs.

**Pourquoi ne pas simplement utiliser Exo7, MIT OpenCourseWare ou d'autres sites ?** Ils sont excellents, et le site les recommande. Maths Libre ajoute un fil conducteur de L1 à M1, du code Python pour chaque notion, et un ton adapté à notre contexte. Les ressources externes sont **liées**, jamais copiées.

## Construire le site toi-même

Utile seulement si tu veux modifier le site ou le tester en local. Le site est construit avec [Quarto](https://quarto.org).

```bash
# 1. Installer Quarto (voir quarto.org) et les dépendances Python
pip install -r requirements.txt

# 2. Prévisualiser avec rechargement automatique
quarto preview

# 3. Construire le site complet dans _site/
quarto render
```

Le site est publié automatiquement sur GitHub Pages à chaque modification de la branche `main` (voir `.github/workflows/publish.yml`).

> **Sur Termux :** Quarto n'a pas de version pour Termux. Fais tes modifications, puis `git push` : GitHub construit le site pour toi, et tu vois le résultat en ligne quelques minutes plus tard.

## Contribuer

Tu peux aider même sans connaître Git à fond : corriger une faute, ajouter un exercice corrigé, signaler un lien mort, relire un chapitre, ou écrire un chapitre « À venir ».

- Lis le guide : [CONTRIBUTING.md](CONTRIBUTING.md)
- Commence par une tâche étiquetée `good first issue`
- Pars du [modèle de fiche](modele/modele-fiche.qmd) pour écrire un chapitre
- Respecte le [code de conduite](CODE_OF_CONDUCT.md)

**Règle importante :** écris avec **tes propres mots**. Ne copie pas de texte sous licence NC (Exo7, MIT OpenCourseWare, etc.) : mets un lien.

## Structure du dépôt

```
math-libre/
├── README.md               ce fichier
├── _quarto.yml             configuration du site
├── index.qmd               page d'accueil
├── algebre-lineaire/       un fichier .qmd par chapitre
├── notebooks/              notebooks Python (un par chapitre rédigé)
├── ressources/             ressources externes gratuites, classées
├── modele/                 modèle de fiche de cours
├── glossaire.qmd, formules.qmd, contribuer.qmd, a-propos.qmd
├── CONTRIBUTING.md, CODE_OF_CONDUCT.md
├── LICENSE, LICENSE-CONTENT.md
└── .github/                workflow de publication, modèles d'issues et de PR
```

## Licences et citation

- **Contenus** (cours, exercices, corrigés, textes) : [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.fr). Voir [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
- **Code** (scripts Python, notebooks, configuration) : licence MIT. Voir [LICENSE](LICENSE).

**Pour citer ce travail :**

> Les contributeurs de Maths Libre, *Maths Libre : mathématiques libres du L1 au Master*, https://tifaniohmf.github.io/math-libre, licence CC BY-SA 4.0.

## Contact

Projet initié par **TifaniohMF**, à Antananarivo. Le plus simple pour poser une question, signaler une erreur ou proposer une idée : [ouvrir une issue](https://github.com/TifaniohMF/math-libre/issues).
