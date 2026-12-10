# Kaggle

Notebooks et scripts réalisés pour trois compétitions Kaggle : reconnaissance de chiffres, prédiction de prix immobiliers et survie sur le Titanic.

## Compétitions

| Dossier | Problème | Méthode | Résultat constaté dans les notebooks |
|---|---|---|---|
| `Digit_Recognizer/` | Reconnaître des chiffres manuscrits (MNIST) | Réseau de neurones convolutif (Keras / TensorFlow) avec batch normalization et dropout | Précision de validation d'environ 99 % sur les dernières époques affichées |
| `House_Prices/` | Prédire le prix de vente de maisons | Analyse exploratoire, ingénierie des variables, traitement des valeurs manquantes et aberrantes, comparaison de modèles de régression | Ridge, XGBoost, Random Forest, Gradient Boosting et SVR comparés ; fichier de soumission produit |
| `Titanic/` | Prédire la survie des passagers | R : tidyverse, mice pour les valeurs manquantes, caret et caretEnsemble, xgboost | Modèles rf, xgbTree, glm, gbm et svm comparés, puis assemblés |

Le score officiel sur le classement Kaggle n'est pas indiqué ici : les résultats ci-dessus sont ceux qui apparaissent dans les sorties des notebooks.

## Contenu

- `Digit_Recognizer/Digit_Recognizer.ipynb` : le réseau de neurones convolutif et son entraînement.
- `Digit_Recognizer/Notes_Tensorflow.ipynb` : notes personnelles sur les réseaux de neurones avec TensorFlow.
- `House_Prices/House_Prices.ipynb` : le pipeline complet, de l'exploration à la soumission.
- `Titanic/Titanic.Rmd` et `Titanic/best_submit.Rmd` : deux versions du script R.

## Données

Les données des compétitions ne sont pas versionnées. Pour reproduire les résultats, téléchargez-les depuis Kaggle :

- `Digit_Recognizer/` : `train.csv` et `test.csv` dans le même dossier que le notebook.
- `House_Prices/` : `train.csv` et `test.csv` dans le même dossier que le notebook.
- `Titanic/` : `train.csv` et `test.csv` dans `../Data/Titanic/`, chemin attendu par les scripts R.

Les points de contrôle TensorFlow et les fichiers de modèles sauvegardés sont générés à l'exécution et ne sont pas versionnés.

## Environnement

- Python : pandas, numpy, scikit-learn, xgboost, lightgbm, mlxtend, tensorflow (keras), matplotlib, seaborn, joblib, jyquickhelper.
- R : tidyverse, ggthemes, mice, caret, caretEnsemble, xgboost.
