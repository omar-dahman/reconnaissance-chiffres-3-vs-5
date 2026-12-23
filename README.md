# Reconnaissance des chiffres manuscrits 3 et 5 — Projet MERR 2026

🇬🇧 [Read this in English](README.en.md)

Projet de modélisation prédictive (ENSIIE, décembre 2026), réalisé en binôme par Omar DAHMAN et Aymen ABD EL DAYEM.

On veut distinguer automatiquement un **3** d'un **5** manuscrit à partir d'une image 16×16 en niveaux de gris. Les deux chiffres ont la même partie basse : toute la différence est dans la moitié haute, ce qui rend le problème moins facile qu'il n'y paraît.

## Ce que contient le projet

On compare **dix classifieurs binaires** :

| Famille | Modèles |
|---|---|
| Modèles linéaires | Régression logistique pénalisée L1 (Lasso) et L2 (Ridge) |
| Modèles génératifs | Bayes naïf gaussien, LDA, QDA régularisée |
| Plus proches voisins | KNN |
| Arbres et ensembles | Arbre CART, bagging, forêt aléatoire, ExtraTrees |

**Protocole :** hyperparamètres choisis par validation croisée à 5 plis sur l'apprentissage seulement, puis une seule évaluation sur le jeu de test. Les modèles sont comparés selon plusieurs métriques (erreur, F1, AUC, perte logistique), les erreurs par chiffre et leur taille.

## Résultats principaux

- **QDA régularisée et ExtraTrees** : 4,3 % d'erreur sur le test (14 erreurs sur 326 images), à égalité.
- **Logistique Lasso** : 6,7 % d'erreur avec seulement **61 pixels sur 256** (62 paramètres, environ 1 000 fois moins que la QDA). C'est pour nous le meilleur compromis.
- La validation croisée sous-estime l'erreur réelle (le test est 1,3 à 4,3 fois plus élevé) : elle sert à classer les modèles et à les régler, seul le test mesure l'erreur réelle.

## Fichiers

- [`projet_MERR_3_vs_5.ipynb`](projet_MERR_3_vs_5.ipynb) : le code complet, avec les résultats et les figures.
- [`rapport.pdf`](rapport.pdf) : le rapport de 5 pages.
- `zip.train.gz` et `zip.test.gz` : les données (base USPS de chiffres manuscrits, 7 291 images d'apprentissage et 2 007 de test). Chaque ligne contient le chiffre puis les 256 pixels, entre −1 et +1.

## Lancer le notebook

Il faut Python 3 avec `numpy`, `matplotlib` et `scikit-learn`. Le notebook lit directement les fichiers `.gz` du dépôt, sans décompression.

```bash
pip install numpy matplotlib scikit-learn jupyter
jupyter notebook projet_MERR_3_vs_5.ipynb
```
