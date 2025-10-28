# Breast-Cancer-Detection-using-Machine-Learning
• Pre-processed medical datasets and performed feature scaling, selection, and visualization for  better model training. 
• Implemented classification algorithms (Logistic Regression, SVM, Random Forest) and achieved  ~95% accuracy. 
• Built a visualization dashboard to compare model performance and provide insights to medical  professionals. 
## Model Selection
### Baseline algorithm checking

* Analyse and build a model to predict if a given set of symptoms lead to breast cancer. This is a binary classification problem, and a few algorithms are appropriate for use. 

* As we do not know which one will perform the best at the point, we will do a quick test on the few appropriate algorithms with default setting to get an early indication of how each of them perform. 

* We will use 10 fold cross validation for each testing.

* The following non-linear algorithms will be used, namely: 
  * Classification and Regression Trees (CART) 
  * Linear Support Vector Machines (SVM)
  * Gaussian Naive Bayes (NB) 
  * k-Nearest Neighbors (KNN).
  * From the initial run, it looks like CART, SVM, GaussianNB and KNN  performed the best with  above 90% mean accuracy.


## Evaluation of algorithm on Standardised Data

Using pipelines to improve the performance of all machine learning algorithms by using standardised dataset  The improvement is likely for all the models. 
