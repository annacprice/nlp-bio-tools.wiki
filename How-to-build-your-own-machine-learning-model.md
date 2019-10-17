To use follow this tutorial you will have to install Docker and use the directory structure provided in this repository.

## Background ##
To build a machine learning (ML) model requires a large training dataset. You should also use testing and validation datasets to evaluate your saved ML model using loadmodel. For a brief introduction to training, testing and validation datasets see [here](https://github.com/annacprice/nlp-bio-tools/wiki/Crash-Course-in-Machine-Learning). Your datasets will first need to be processed by pdf2nlp before they can be used with mlpipe.

As well as extracting the text from the pdfs, pdf2nlp uses a NLP pipeline to create a clean tokenized representation of the text. As part of this pipeline, pdf2nlp uses a list of stopwords (pdf2nlp/data/biostopwords.txt) relevant to academic biomedical articles to remove common words which we don't want the model in mlpipe to fit to. By copying the layout of the file, you can create your own list of stopwords (note that this file must also be named biostopwords.txt in order to be used by the program). A US-UK English dictionary (pdf2nlp/data/ustouk.txt) is also used to convert all the text to UK English. This is to improve the accuracy of the ML model (i.e. without this stage equivalent words in UK and US English which have different spellings may counted as two seperate tokens). Note that pdf2nlp uses pdfminer which can only extract embedded text and cannot process scanned pdfs.
 

To use mlpipe you must select a vectorizer. The choice of vectorizer will affect the feature selection using either token counts with [CountVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html) or Term Frequency - Inverse Document Frequency weighted counts with [TfidfVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html). Both will select the top 750 features and use bigrams (i.e. will look for paired tokens as well as standalone). As well as selecting a vectorizer, you can also select which ML algorithm you wish to use. When building a new ML model it's best to try a few different vectorizers and algorithms to determine what works best for your data.

mlpipe produces two pkl files which are required by loadmodel to use the saved ML model. The vectorizer.pkl contains the mapping of the selected features to a hash table. It allows new documents to be mapped to the same hash table and hence be evaluated by the ML model saved in the model.pkl. mlpipe also produces a results file and ROC curve allowing you to evaluate the performance of your ML model.

## Using the software ##

### pdf2nlp ###
The first stage is to create a list of tokens from each pdf using pdf2nlp. pdf2nlp takes an input pdf and parses the text. The parsed text is then processed by a NLP pipeline that returns stemmed tokens, which the machine learning algorithm in mlpipe can fit to. 

#### Setup: ####
* All the input pdfs should be placed in pdf2nlp/data/papers
* The output txt files will be saved to pdf2nlp/data/output
* There should be a list of stopwords in pdf2nlp/data/biostopwords.txt
* A US-UK English dictionary should be in pdf2nlp/data/ustotuk.txt

Download the image from Docker Hub:
```
docker pull annacprice/pdf2nlp:1.1
```
To run the application in a Docker container:
```
cd pdf2nlp
docker run -v $(pwd)/data:/data --rm pdf2nlp
```

### mlpipe ###
Now that each pdf has been converted to a list of tokens, we can use mlpipe to build the machine learning model. mlpipe provides several vectorizers and ML algorithms which can be used to build the model. 

#### Setup: ####
* The postive and negative datasets should first be processed using pdf2nlp. The positive dataset should then be placed in mlpipe/data/text/positive and the negative dataset in mlpipe/data/text/negative
* A results file and ROC curve are saved to mlpipe/data/output, along with the saved vectorizer and model (vectorizer.pkl and model.pkl) which can be used by loadmodel

The following vectorizers are available:
* [CountVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html)
* [TfidfVectorizer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html)

and the following ML algorithms:

* [KNeighborsClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html) for k=5
* [SVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html)
* [MultinomialNB](https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.MultinomialNB.html)
* [BernoulliNB](https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.BernoulliNB.html)
* [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)

Download the image from Docker Hub:
```
docker pull annacprice/mlpipe:1.1
```

So for example to run the application in a Docker container with the TfidfVectorizer and the LogisticRegression model:
```
cd mlpipe
docker run -v $(pwd)/data:/data --rm mlpipe TfidfVectorizer LogisticRegression
```
#### Evaluating the results from mlpipe ####
mlpipe produces a receiver operator characteristic (ROC) curve for 10-fold cross validation of the training dataset, to help evaluate the performance of your model. For the 10-fold cross validation, the dataset is randomly divided into 10 groups. The classifier then uses 9/10 of the set for training holding back 1/10 for testing, iterating through the entire dataset. The ROC is a plot of the true positive rate vs the false positive rate for various predictions of the model at different thresholds between 0 and 1. On average, a well performing model will assign a higher probability to a random true positive occurrence than a true negative (i.e the curve will bow up to the top left of the plot). The area under the ROC curve (AUC) indicates how likely it is that the model will predict a higher probability for the true positive cases than the true negative cases. An AUC of 1.0 would indicate a "perfect" model.
 
The mlpipe.txt file also includes metrics such as the percentage accuracy, Matthews correlation coefficient (MCC), precision and recall, and F1-score. Briefly:
* **percentage accuracy**: percentage of documents correctly classified
* **Matthews correlation coefficient**: the MCC ranges from -1 to 1, where a value of -1 would indicate a classifier which is completely wrong and a value of 1 would indicate a completely correct classifier
* **precision** and **recall**:  A high precision and low recall for the positive class would indicate a greater number of false negatives than false positives. A low precision and high recall for the negative class would also indicate the same. 
* **F1-score**: F1-score acts as a weighted average of the precision and recall

Once your happy with the results of your ML model, you can use the vectorizer.pkl and model.pkl with loadmodel to make predictions on new data.