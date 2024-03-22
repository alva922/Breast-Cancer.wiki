Welcome to the Breast-Cancer wiki!
[A Comparative Analysis of Breast Cancer ML/AI Binary Classifications](https://wp.me/pdMwZd-2nR)

This study is dedicated to #BreastCancerAwarenessMonth2022 #breastcancer #BreastCancerDay @Breastcancerorg @BCAction @BCRFcure @NBCF @LivingBeyondBC @breastcancer @TheBreastCancer @thepinkribbon @BreastCancerNow.

One of the most common cancer types is [breast cancer](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7349542/) (BC), and early diagnosis is the most important thing in its treatment. Recent studies have shown that BC can be accurately predicted and diagnosed using [machine learning (ML)](https://www.ijert.org/breast-cancer-classification-using-python-programming-in-machine-learning) technology. 

Specifically, ML allows the [integration](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8612371/) or combination of different layers of data, such as those from medical images, laboratory results, clinical outcomes, biomarkers, and biological features for better prognostication and stratification of BC patients.

Our objective is to compare different [supervised ML](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8612371/), [deep learning (DL)](https://medium.com/@alnurito/breast-cancer-classification-using-machine-learning-989c09d5e65d) and [data mining](https://www.kaggle.com/code/itsmohammadshahid/eda-breast-cancer-prediction) techniques for the early detection of BC. The idea is to analyze BC data based on its characteristics and identify the effectiveness of clustering and classification instructions for analyzing and fitting various ML models. We tested the performance of ML models by looking at their accuracies, sensitivities,  specificities, and other metrics. Results obtained with the best ML model with most dominant features included showed the highest classification accuracy (~99%), and the proposed approach revealed the enhancement in accuracy performances. These results indicated the potential to open new opportunities in the [BC research](https://www.researchgate.net/publication/355043025_Analysis_Of_Breast_Cancer_Data_Using_Machine_Learning_Techniques).

## Contents:

[State-of-the-Art](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#state-of-the-art)
[Scope](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#scope)
[Methodology](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#methodology)
[Prerequisites](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#prerequisites)
[Scikit-Learn Dataset](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#scikit-learn-dataset)
[Feature Boxplots vs X-Plots](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#feature-boxplots-vs-x-plots)
[EDA Error Bar QC](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#eda-error-bar-qc)
[Binary PCA Clusters](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#binary-pca-clusters)
[%matplotlib notebook](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#matplotlib-notebook)
[#for loop ends](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#for-loop-ends)
[#for loop ends](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#for-loop-ends-1)
[plt.show()](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#plt-show)
[LR vs KNN Decision Boundaries](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#lr-vs-knn-decision-boundaries)
[FE + HPO + LR + GB Models](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#fe-hpo-lr-gb-models)
[EDA + HPO + 5 Models](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#eda-hpo-5-models)
[TechVidvan NN Model](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#techvidvan-nn-model)
[8 Input Images + LR + SVM + NN Models](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#8-input-images-lr-svm-nn-models)
[CoderzColumn ML Interpretation](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#coderzcolumn-ml-interpretation)
[Lime LR Model Explanation](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#lime-lr-model-explanation)
[Conclusions](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#conclusions)
[Continue Reading](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#continue-reading)
[References](https://newdigitals.org/2022/10/25/a-comparative-analysis-of-breast-cancer-ml-ai-binary-classifications/#references)

https://newdigitals603757545.files.wordpress.com/2022/10/pdxplotscatter.png

https://newdigitals603757545.files.wordpress.com/2022/10/pdxplotscatter.png

https://newdigitals603757545.files.wordpress.com/2022/10/bcdecisionclusters.png

![breast_ml_interpret](https://github.com/alva922/Breast-Cancer/assets/102867612/1ad960f7-dd68-4636-a615-55d2b895f1b0)
![breastcancercalibrationcurves](https://github.com/alva922/Breast-Cancer/assets/102867612/a2d95d10-d665-4c95-b580-81d424f16c09)
![breastcancer_roccurve](https://github.com/alva922/Breast-Cancer/assets/102867612/d925d246-c56a-445a-a8b1-5956d1cdb74d)
![techvidvannnbreastcancer](https://github.com/alva922/Breast-Cancer/assets/102867612/fdb92c05-ecb5-42db-bcd4-7241f4600345)
