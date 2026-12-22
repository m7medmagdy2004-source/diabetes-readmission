# Early Hospital Readmission in Diabetic Patients

An end-to-end data mining project: can hospital records tell us which diabetic patients return within 30 days?

![Cover](linkedin_1_cover.png)

## Data
[Diabetes 130-US Hospitals for Years 1999-2008](https://archive.ics.uci.edu/dataset/296) (UCI Machine Learning Repository): 101,766 visits, 50 columns. The raw data is not included here.

## Steps
1. Data warehouse (star schema) and OLAP
2. Data cleaning and Attribute-Oriented Induction
3. Association rules with FP-Growth
4. PCA (11 numeric features to 9 components)
5. Classification: Decision Tree, Naive Bayes, k-NN

## Results (test set)
| Model | ROC-AUC | Recall | Precision |
|---|---|---|---|
| Decision Tree | 0.653 | 52% | 18% |
| Naive Bayes (categorical) | 0.653 | 48% | 18% |
| k-NN on PCA | 0.637 | 40% | 18% |
| Naive Bayes (Gaussian, PCA) | 0.620 | 41% | 18% |

Always predicting "no" scores 88.6% accuracy and finds no one, so accuracy alone is misleading. The models are moderate and are not a diagnostic tool.

## How to run
1. `pip install -r requirements.txt`
2. Download the dataset ZIP from UCI and put it next to the notebook (on Google Colab the notebook asks you to upload it).
3. Run all cells of `Diabetes_End_to_End_Pipeline.ipynb`.

## Author
Mohamed Magdy Ahmed, Faculty of Artificial Intelligence, Badr University in Assiut
