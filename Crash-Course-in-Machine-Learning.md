## What is machine learning? ##
Machine learning algorithms have the ability to automatically learn from data without explicit programming. They can be broadly split into three types: supervised, unsupervised and reinforcement. In general, machine learning algorithms work by inferring a function that maps input data to discrete classes. This mapping can be saved to create a machine learning model that can be used to classify new unseen data. To build a machine leaning requires the use of a large training dataset. 

## Training, testing and validation datasets ##
A **training** dataset is used to train the machine learning algorithm, it should be reflective of the "real world" data that the resultant saved machine model is likely to encounter. The **testing** dataset acts as an early evaluation of the machine learning model during the training. After evaluating the results from the testing dataset, the ML model can be further fine-tuned. Although the algorithm is not explictly fitted to the testing dataset it used during the training process, and alone does not act as a fair evaluation of our model.  A **validation** dataset of completely unseen data is evaluated the finalised model in order to give an unbiased evaluation of its performance.

### Building a training dataset ###

NLP-Bio-Tools uses supervised machine learning for binary classification. To build a model, a large labelled training dataset is required that includes positive (belonging to a group) and negative (not belonging to a group) classes. To avoid bias, the training dataset should be balanced with an equal number of positive and negative documents. If you have a severly unbalanced dataset you should look at under or oversampling one of the classes.

## Natural Language Processing ##

## Feature Selection ##

## Machine learning algorithms for text classification ##
It's important to choose a ML algorithm that is appropriate for your data. Algorithms that generally perform well for text classifcation tasks include: Naive Bayes, k-Nearest Neighbours, Regression Models, Decision Trees, Support Vector Machines, and Neural Networks.

NLP-Bio-Tools uses [scikit learn](https://scikit-learn.org) to provide the following ML algorithms: Multinomial Naive Bayes, Bernoulli Naive Bayes, K-Nearest Neighbours, Logistic Regression and Support Vector Classification.
