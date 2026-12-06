# White Wine Quality Classification

## Abstract

This project applies machine learning classification techniques to predict white wine quality using the UCI Wine Quality dataset. The dataset contains 4,898 observations and 11 numerical physicochemical features. Using PyCaret, 14 classification models were evaluated through three-fold stratified cross-validation. The Extra Trees Classifier achieved the best weighted F1 score of 0.6164 during cross-validation and a holdout testing accuracy of 70.27%, a weighted F1 score of 0.6910, and an AUC of 0.8757. Hyperparameter tuning did not improve performance, so the original model was retained. Alcohol was identified as the most important predictive feature.

## Dataset

[UCI Wine Quality Dataset](https://archive.ics.uci.edu/dataset/186/wine+quality)

## Experimental Results

| Performance Metric | Result |
|---|---|
| Best Model | Extra Trees Classifier |
| Cross-Validation Accuracy | 63.01% |
| Cross-Validation F1 | 0.6164 |
| Testing Accuracy | 70.27% |
| Testing F1 | 0.6910 |
| Testing AUC | 0.8757 |

## Technologies Used

- Python 3.11
- PyCaret 3.3.2
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab

## Limitations

Class imbalance affected the prediction of rare quality ratings. Duplicate observations may also inflate estimated model performance.

## Video Presentation

Video link pending.

## License

This project is licensed under the MIT License.
