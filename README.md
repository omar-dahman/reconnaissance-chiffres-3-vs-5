# Reconnaissance des chiffres manuscrits 3 et 5 — Projet MERR 2026
# Handwritten digit recognition: 3 vs 5 — MERR project 2026

[Français](#français) · [English](#english)

## Français

Projet de modélisation prédictive (ENSIIE, décembre 2026), réalisé en binôme par Omar DAHMAN et Aymen ABD EL DAYEM.

On veut distinguer automatiquement un **3** d'un **5** manuscrit à partir d'une image 16×16 en niveaux de gris. Les deux chiffres ont la même partie basse : toute la différence est dans la moitié haute, ce qui rend le problème moins facile qu'il n'y paraît.

### Ce que contient le projet

On compare **dix classifieurs binaires** :

| Famille | Modèles |
|---|---|
| Modèles linéaires | Régression logistique pénalisée L1 (Lasso) et L2 (Ridge) |
| Modèles génératifs | Bayes naïf gaussien, LDA, QDA régularisée |
| Plus proches voisins | KNN |
| Arbres et ensembles | Arbre CART, bagging, forêt aléatoire, ExtraTrees |

**Protocole :** hyperparamètres choisis par validation croisée à 5 plis sur l'apprentissage seulement, puis une seule évaluation sur le jeu de test. Les modèles sont comparés selon plusieurs métriques (erreur, F1, AUC, perte logistique), les erreurs par chiffre et leur taille.

### Résultats principaux

- **QDA régularisée et ExtraTrees** : 4,3 % d'erreur sur le test (14 erreurs sur 326 images), à égalité.
- **Logistique Lasso** : 6,7 % d'erreur avec seulement **61 pixels sur 256** (62 paramètres, environ 1 000 fois moins que la QDA). C'est pour nous le meilleur compromis.
- La validation croisée sous-estime l'erreur réelle (le test est 1,3 à 4,3 fois plus élevé) : elle sert à classer les modèles et à les régler, seul le test mesure l'erreur réelle.

### Fichiers

- [`projet_MERR_3_vs_5.ipynb`](projet_MERR_3_vs_5.ipynb) : le code complet, avec les résultats et les figures.
- [`rapport.pdf`](rapport.pdf) : le rapport de 5 pages.
- `zip.train.gz` et `zip.test.gz` : les données (base USPS de chiffres manuscrits, 7 291 images d'apprentissage et 2 007 de test). Chaque ligne contient le chiffre puis les 256 pixels, entre −1 et +1.

### Lancer le notebook

Il faut Python 3 avec `numpy`, `matplotlib` et `scikit-learn`. Le notebook lit directement les fichiers `.gz` du dépôt, sans décompression.

```bash
pip install numpy matplotlib scikit-learn jupyter
jupyter notebook projet_MERR_3_vs_5.ipynb
```

---

## English

Predictive modelling project (ENSIIE, December 2026), done in pairs by Omar DAHMAN and Aymen ABD EL DAYEM.

The goal is to automatically tell a handwritten **3** from a handwritten **5**, using a 16×16 grayscale image. Both digits share the same lower part: the whole difference lies in the upper half, which makes the problem harder than it looks.

### What the project covers

We compare **ten binary classifiers**:

| Family | Models |
|---|---|
| Linear models | Penalized logistic regression, L1 (Lasso) and L2 (Ridge) |
| Generative models | Gaussian naive Bayes, LDA, regularized QDA |
| Nearest neighbours | KNN |
| Trees and ensembles | CART tree, bagging, random forest, ExtraTrees |

**Protocol:** hyperparameters are tuned by 5-fold cross-validation on the training set only, then each model is evaluated once on the test set. Models are compared on several metrics (error, F1, AUC, log loss), on their per-digit errors and on their size.

### Main results

- **Regularized QDA and ExtraTrees**: 4.3% test error (14 errors out of 326 images), tied.
- **Lasso logistic regression**: 6.7% error using only **61 of 256 pixels** (62 parameters, about 1,000 times fewer than QDA). In our view, the best trade-off.
- Cross-validation underestimates the real error (test error is 1.3 to 4.3 times higher): it is useful to rank and tune models, but only the test set measures the real error.

### Files

- [`projet_MERR_3_vs_5.ipynb`](projet_MERR_3_vs_5.ipynb): the full code, with results and figures (in French).
- [`rapport.pdf`](rapport.pdf): the 5-page report (in French).
- `zip.train.gz` and `zip.test.gz`: the data (USPS handwritten digits, 7,291 training and 2,007 test images). Each line holds the digit followed by the 256 pixel values, between −1 and +1.

### Running the notebook

You need Python 3 with `numpy`, `matplotlib` and `scikit-learn`. The notebook reads the `.gz` files from the repository directly, no need to unzip them.

```bash
pip install numpy matplotlib scikit-learn jupyter
jupyter notebook projet_MERR_3_vs_5.ipynb
```
