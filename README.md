# Iris Classification — Comparative Machine Learning

An undergraduate coursework portfolio adaptation by Abdinajib Mahamed, comparing six classification approaches on the Iris dataset.

## Methodology

- 150 samples, four numerical features, three species.
- Stratified 80/20 split (120 training, 30 test), random seed 42.
- Scaling fitted on training data within pipelines for logistic regression, KNN and SVM. Rule thresholds derived from training class means.
- Accuracy, macro precision, recall, F1 and confusion matrices.

## Results

| Model | Accuracy | Macro F1 | Correct |
|---|---:|---:|---:|
| Decision Tree | 96.67% | 0.9666 | 29/30 |
| Gaussian Naive Bayes | 96.67% | 0.9666 | 29/30 |
| Support Vector Machine | 96.67% | 0.9666 | 29/30 |
| Rule-Based Classifier | 93.33% | 0.9333 | 28/30 |
| Logistic Regression | 93.33% | 0.9333 | 28/30 |
| K-Nearest Neighbors | 93.33% | 0.9327 | 28/30 |

## Reproduce

```bash
python -m pip install -r requirements.txt
jupyter notebook iris_classification.ipynb
```

Run all cells in order. The notebook was executed successfully using Python 3.13.5 and the listed numerical library versions. Results are also provided in `results.csv`.

## Dataset and limitations

The dataset is loaded through `sklearn.datasets.load_iris`; see the scikit-learn dataset documentation and Fisher (1936), *The use of multiple measurements in taxonomic problems*. No separate dataset files are redistributed.

This is a small educational benchmark with one fixed holdout. No cross-validation, independent external validation or statistically significant superiority is established. Comparing models on this holdout is exploratory, not an unbiased estimate of a subsequently selected model.

Originally developed as undergraduate coursework. Public sharing is subject to applicable course academic-integrity rules.

## Experimental Evidence

### Final Model Comparison

![Model comparison](evidence/12_final_model_comparison.png)

### Flower Species Separability

![Species separability](evidence/13_species_separability.png)

### Decision Tree Evaluation

![Decision Tree](evidence/05_decision_tree.png)

### Stratified Data Split

![Data split](evidence/04_stratified_data_split.png)

## Further Documentation

- [Technical Report](docs/TECHNICAL_REPORT.md)
- [Original Experimental Evidence](evidence/)
- [Experimental Results](results.csv)
- [Complete Implementation](iris_classification.ipynb)
