# PCA-augmentation
This work allows augmenting training data using nested distillations of data vectors based on principal component analysis. This approach efficiently extends the amount of training data for deep learning and increases classification accuracy.

The code accompanies the article "_Training Data Augmentation with Data Distilled by the Principal Component Analysis_" by Nikolay M. Sirakov, Tahsin Shahnewaz, and Arie Nakhmani.

## Dataset links:
**Heart Disease dataset**
[https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset/data](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset/data)

**Diabetes dataset**
[https://www.kaggle.com/datasets/akshaydattatraykhare/diabetes-dataset](https://www.kaggle.com/datasets/akshaydattatraykhare/diabetes-dataset)

**Breast Cancer dataset**
[https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data)

## Code Description
The code is available here: [CODE](https://github.com/nakhmani/PCA-augmentation)

The 2 MATLAB files are for processing healthy class "heart0" and diseased class "heart1" and produce distilled vectors. One needs to change the value of "n" to change the number of distilled vectors and to change the name of the recorded CSV file at the last line of the code.

Python notepad classifies original data combined with the distilled dataset for heart disease.  




