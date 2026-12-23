# Handwritten digit recognition: 3 vs 5 — MERR project 2026

🇫🇷 [Lire en français](README.md)

Predictive modelling project (ENSIIE, December 2026), done in pairs by Omar DAHMAN and Aymen ABD EL DAYEM.

The goal is to automatically tell a handwritten **3** from a handwritten **5**, using a 16×16 grayscale image. Both digits share the same lower part: the whole difference lies in the upper half, which makes the problem harder than it looks.

## What the project covers

We compare **ten binary classifiers**:

| Family | Models |
|---|---|
| Linear models | Penalized logistic regression, L1 (Lasso) and L2 (Ridge) |
| Generative models | Gaussian naive Bayes, LDA, regularized QDA |
| Nearest neighbours | KNN |
| Trees and ensembles | CART tree, bagging, random forest, ExtraTrees |

**Protocol:** hyperparameters are tuned by 5-fold cross-validation on the training set only, then each model is evaluated once on the test set. Models are compared on several metrics (error, F1, AUC, log loss), on their per-digit errors and on their size.

## Main results

- **Regularized QDA and ExtraTrees**: 4.3% test error (14 errors out of 326 images), tied.
- **Lasso logistic regression**: 6.7% error using only **61 of 256 pixels** (62 parameters, about 1,000 times fewer than QDA). In our view, the best trade-off.
- Cross-validation underestimates the real error (test error is 1.3 to 4.3 times higher): it is useful to rank and tune models, but only the test set measures the real error.

## Files

- [`projet_MERR_3_vs_5.ipynb`](projet_MERR_3_vs_5.ipynb): the full code, with results and figures (in French).
- [`rapport.pdf`](rapport.pdf): the 5-page report (in French).
- `zip.train.gz` and `zip.test.gz`: the data (USPS handwritten digits, 7,291 training and 2,007 test images). Each line holds the digit followed by the 256 pixel values, between −1 and +1.

## Running the notebook

You need Python 3 with `numpy`, `matplotlib` and `scikit-learn`. The notebook reads the `.gz` files from the repository directly, no need to unzip them.

```bash
pip install numpy matplotlib scikit-learn jupyter
jupyter notebook projet_MERR_3_vs_5.ipynb
```
