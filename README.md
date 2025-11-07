# MSCS_634_Lab_2

## Lab Purpose

This lab explores the performance of K-Nearest Neighbors (KNN) and Radius Neighbors (RNN) classifiers on the Wine Dataset from sklearn, which contains three classes of wine characterized by 13 chemical properties. The primary objective is to analyze how different parameter values influence classification accuracy and to compare the effectiveness of these two neighbor-based approaches. By systematically testing various k values (1, 5, 11, 15, 21) for KNN and radius values (350, 400, 450, 500, 550, 600) for RNN, we gain insights into parameter sensitivity and model behavior, ultimately guiding the selection of optimal hyperparameters for classification tasks.

## Key Insights from Accuracy Trends

The experimental results revealed distinct performance patterns for each algorithm. KNN demonstrates exceptional performance on this dataset, achieving 97.22% accuracy at k=1 and k=5, and reaching perfect 100% accuracy for k values of 11, 15, and 21. This trend suggests that moderate to larger k values provide better generalization by reducing sensitivity to local noise and outliers, while the dataset's well-separated classes benefit from considering multiple neighbors. In contrast, RNN shows a declining accuracy trend as the radius increases, starting at 72.22% for radius=350 and decreasing to 66.67% for radius=550 and 600. This degradation occurs because larger radii incorporate increasingly distant neighbors that may belong to different classes, thereby diluting the predictive signal from the most relevant nearby samples. The superior performance of KNN (100% vs. ~70% for RNN) indicates that for this dataset, a fixed number of nearest neighbors is more effective than a fixed distance threshold, likely due to the uniform feature scaling and well-defined class boundaries in the wine chemical feature space.

## Challenges faced:
I didnot face any challenge while implementing KNN and RNN Algorithms.