To use follow this tutorial you will have to install Docker and use the directory structure provided in this repository.

## Background Concepts ##

### Building a training dataset ###

The machine learning (ML) model built by NLP-Bio-Tools is a binary classification model. To build a model, a large training dataset is required that includes positive (belonging to a group) and negative (not belonging to a group) classes. The training dataset should be reflective of the "real world" data that the saved ML model is likely to encounter. To avoid bias, the training dataset should be balanced with an equal number of positive and negative documents. If you have a severly unbalanced dataset you should look at using under or oversampling one of the classes.

### Natural Language Processing ###

### Machine learning algorithms for text classification ###

### How to evaluate the performance of a ML model ###

## Using the software ##

### pdf2nlp ###
The first stage is to create a list of tokens from each pdf using pdf2nlp. pdf2nlp takes an input pdf and parses the text. The parsed text is then processed by a NLP pipeline that returns stemmed tokens, which the machine learning algorithm in mlpipe can fit to. Note that pdf2nlp uses pdfminer which can only extract embedded text and cannot process scanned pdfs.

pdf2nlp uses a list of stopwords (pdf2nlp/data/biostopwords.txt) relevant to academic biomedical articles to remove common words which we don't want the model in mlpipe to fit to. By copying the layout of the file, you can create your own list of stopwords (note that this file must also be named biostopwords.txt in order to be used by the program).

A US-UK English dictionary (pdf2nlp/data/ustouk.txt) is also used to convert all the text to UK English. This is to improve the accuracy of the ML model (i.e. without this stage equivalent words in UK and US English which have different spellings may counted as two seperate tokens).  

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
Now that each pdf has been converted to a list of tokens, we can use mlpipe to build the machine learning model. mlpipe provides several vectorizers and ML algorithms which can be used to build the model. When building a new ML model it's best to try a few different vectorizers and algorithms to determine what works best for your data.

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
Once your happy with the results of your ML model, you can use the vectorizer.pkl and model.pkl with loadmodel to make predictions on new data.