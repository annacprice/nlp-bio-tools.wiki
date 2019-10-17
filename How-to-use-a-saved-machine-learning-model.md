To follow this tutorial you will have to install Docker and use the directory structure provided in this repository.

## Background ## 

loadmodel can be used to predict the class of the tokenised txt files using the saved ML model from mlpipe. In the context of building a machine learning model, it has two functions: either it can be used to evaluate testing datasets, to help refine the performance of your machine learning model, or once the ML model has been finalised it can be used to evaluate a validation dataset. In both cases, loadmodel should only be used to evaluate documents which have not been used in the training dataset.

A model built by mlpipe consists of two files: a vectorizer (vectorizer.pkl) and the saved model itself (model.pkl). loadmodel uses these files to predict the class of new pdf documents. But before predicting the class of new documents, they first must be processed using pdf2nlp to create tokenized txt files. Note that pdf2nlp uses pdfminer which can only extract embedded text and cannot process scanned pdfs.

## Using the software ##

### pdf2nlp ###
The first stage is to create a list of tokens from each pdf using pdf2nlp. pdf2nlp takes an input pdf and parses the text. The parsed text is then processed by a NLP pipeline that returns stemmed tokens, which are used by loadmodel to fit the saved ML model to the data. 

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

### loadmodel ###
loadmodel takes the saved machine learning model from mlpipe and uses it to predict the class of new documents. 

#### Setup: ####
* The saved vectoriser and model should be placed in loadmodel/data/models 
* The txt files you wish to evaluate should be placed in loadmodel/data/text
* A results file is saved to loadmodel/data/output

Download the image from Docker Hub:
```
docker pull annacprice/loadmodel:1.1
```
To run the application in a Docker container:
```
cd loadmodel
docker run -v $(pwd)/data:/data --rm loadmodel vectorizer.pkl model.pkl
```
#### Evaluating the results from loadmodel ####
