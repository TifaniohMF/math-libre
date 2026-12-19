# Guide de contribution

Merci de vouloir aider ! Ce guide explique comment proposer une modification.

## Types de contributions

- Correction de faute, d'erreur de maths ou de lien mort
- Nouvel exercice corrigé
- Nouveau chapitre (à partir de `modele/modele-fiche.qmd`)
- Notebook Python
- Nouvelle ressource externe (gratuite et légale)
- Traduction ou entrée de glossaire

## Premiers pas

1. Fais un **fork** du dépôt.
2. Clone-le et crée une branche : `git checkout -b chap03-exercices`
3. Installe Quarto et les dépendances (voir `README.md`), puis lance `quarto preview`.
4. Modifie, vérifie le rendu, puis `git commit` et `git push`.
5. Ouvre une **pull request** vers `main`.

## Conventions

**Fichiers**

- Un chapitre = un fichier `NN-titre-court.qmd` (ex. `03-espaces-vectoriels.qmd`).
- Noms en minuscules, sans accents ni espaces.
- Images en SVG ou PNG compressé (moins de 100 Ko), avec un texte alternatif.

**Mathématiques**

- LaTeX avec `$...$` et `$$...$$`.
- Chaque exercice a une difficulté (★, ★★, ★★★) et un **corrigé complet** dans un bloc `<details>`.
- Vérifie les calculs, idéalement avec Python (NumPy ou SymPy).

**Code**

- Python 3, code court et commenté, reproductible (graine aléatoire fixée si besoin).

**Commits** (en français, à l'impératif) : `Ajoute 3 exercices au chapitre 2`, `Corrige une coquille dans le théorème du rang`.

## Règles de licence

- Tes contenus sont publiés sous **CC BY-SA 4.0**, ton code sous **MIT**.
- **N'importe pas de texte copié** depuis une source sous licence NC (Exo7, MIT OCW, etc.) : écris avec tes mots et ajoute un lien.
- Cite tes sources quand tu t'en inspires.

## Checklist avant la pull request

- [ ] `quarto preview` s'affiche sans erreur
- [ ] Les formules s'affichent correctement
- [ ] Chaque exercice a son corrigé
- [ ] Les liens fonctionnent
- [ ] Aucun contenu sous licence incompatible

## Relecture

Un mainteneur relit chaque pull request, en général sous une semaine. Les remarques portent sur l'exactitude des maths, la clarté et la légèreté de la page.

Voir aussi le [code de conduite](CODE_OF_CONDUCT.md).
