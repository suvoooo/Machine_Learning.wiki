## Machine_Learning Wiki: 

Below is a brief description of the contents of the repository. 

### ML Projects/Tutorials : 
 
1. _Ridge and Lasso (L1 & L2 Regression)_ : Simple example of L1 and L2 regularization techniques are described here using the Boston House data and Breast Cancer data-set. Along with the complete workflow, why L1 regularization leads to feature selection are described in detail [here](https://towardsdatascience.com/ridge-and-lasso-regression-a-complete-guide-with-python-scikit-learn-e20e34bcbf0b). [ Codes ](https://github.com/suvoooo/Machine_Learning/blob/master/RidgeandLin.py). 

2. _Understanding PCA_: An example of correctly applying PCA using the Breast cancer data-set was shown. How dimensionality reduction helps us in simplifying problems are discussed. Codes used are influenced and modified from the original example given in [Prof. Andreas Muller's](https://amueller.github.io/) book. More description [here](https://towardsdatascience.com/dive-into-pca-principal-component-analysis-with-python-43ded13ead21). [ Codes ]()

3. _Example of Pipeline in ML_: Using [Scikit-Learn Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html) to apply a list of transforms and a final estimator. A simple example of applying PCA + SVM using pipeline on the [red wine quality data-set](https://www.kaggle.com/uciml/red-wine-quality-cortez-et-al-2009) for classification task was shown. Since Grid Search method is also applied to find the best parameters, a detailed explanation of the workflow can be found [here](https://towardsdatascience.com/a-simple-example-of-pipeline-in-machine-learning-with-scikit-learn-e726ffbb6976). [ Codes ]() 

4. _Support Vector Machine_: Theory of Support Vector machine algorithm were discussed in two separate posts in TDS, [Decision Rule](https://towardsdatascience.com/understanding-support-vector-machine-part-1-lagrange-multipliers-5c24a52ffc5e) and [Mercer's Theorem and Kernels](https://towardsdatascience.com/understanding-support-vector-machine-part-2-kernel-trick-mercers-theorem-e1e6848c6c4d). However, plotting the decision boundary including the support vectors can be little tricky. This is also discussed using the breast-cancer data-set. For more to read check [TDS](https://towardsdatascience.com/visualizing-support-vector-machine-decision-boundary-69e7591dacea). [ Codes ](https://github.com/suvoooo/Machine_Learning/blob/master/SVM_Decision_Boundary/Decision_Boundary_SVM.ipynb). 

5. _Classification using Density Based Clustering_: DBSCAN algorithm was used to spatially cluster the weather stations in Canada. This was one of the projects in the IBM Data-Science course. Theory of DBSCAN algorithm was described in detail in [TDS](https://towardsdatascience.com/dbscan-algorithm-complete-guide-and-application-with-python-scikit-learn-d690cbae4c5d) including codes etc. [Codes](https://github.com/suvoooo/Machine_Learning/blob/master/DBSCAN_Complete/DBSCAN_Medium.ipynb). 

6. _Decision Tree_ : Using Bank Marketing data-set Decision Tree algorithm was used to classify whether a client will subscribe to term deposit or not. The classification was based on Gini Impurity and detailed description of the theory and explanations of the codes can be found in [TDS post](https://towardsdatascience.com/understanding-decision-tree-classification-with-scikit-learn-2ddf272731bd). [ Folder ](https://github.com/suvoooo/Machine_Learning/tree/master/DecsTree). 

7. _Consumer Complaint Classification_ :  Perform  classification using the consumer complaint data-set to determine which class a complain belongs to. Several classifiers -- SVM, Random Forest, Logistic Regression, Multinomial Naive Bayes were tested. For converting text to TF-IDF feature matrix, [TfidfVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html) is used. The original post was written by [Susan Li in TDS](https://towardsdatascience.com/multi-class-text-classification-with-scikit-learn-12f1e60e0a9f). 

8. _Bayesian Approach to ML_ : 

    * _Conjugate Priors_ : Concept of conjugate priors, why and when they are useful are discussed in detail in a [TDS post](https://towardsdatascience.com/understanding-conjugate-priors-21b2824cddae). The [notebook](https://github.com/suvoooo/Machine_Learning/blob/master/Conjugate_prior/Conjugate_Prior.ipynb) should be pretty self-explanatory. 

    * _Expectation Maximization Algorithm_ : Possibly one of the most important concepts of probabilistic ML. Discussed in detail with a reference to Gaussian Mixture Model. For detailed post check [TDS](https://towardsdatascience.com/latent-variables-expectation-maximization-algorithm-fb15c4e0f32c). The [Notebook](https://github.com/suvoooo/Machine_Learning/blob/master/ExMax_ALgo/LVM.ipynb) should be self-explanatory too!   

9. _Data Cleaning_ : This is a rather basic/intermediate intro to data cleaning using Pandas. IMDB Movie data-set was used to show various examples. 