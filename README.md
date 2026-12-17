# Iris flower classifier

This project uses machine learning classification algorithms to predict the species of an Iris flower based on its sepal and petal measurements.

## How to run
1. Open the notebook in Google Colab (or Jupyter).
2. Runtime > Run all. No extra files are needed.

## Results (test set)
| Model | Accuracy |
|---|---|
| Baseline (most frequent) | 33.33% |
| k-nearest neighbours (k = 3) |1.0 |
| Decision tree |1.0 |

![Confusion Matrix](confusion_matrix.png)
![Confusion Matrix](knn_confusion.png)


## Conclusion
I would choose the K-Nearest Neighbours (KNN) model because it provides good classification accuracy on the Iris dataset. It classifies flowers based on similarities between their features. Compared with the baseline model, KNN performs better at identifying different flower species. Therefore, I consider KNN a suitable choice for this classification task.
