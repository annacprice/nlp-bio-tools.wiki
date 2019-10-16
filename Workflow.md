## Workflow ##
<img height="400" src="https://github.com/annacprice/nlp-bio-tools/blob/master/workflow.png" />

The workflow for NLP-Bio-Tools is shown above. The first stage of the workflow is to extract and stem the text from the input pdfs (pdf2nlp). The workflow then diverges depending on whether you want to train a new ML model (mlpipe) or use a previously saved model to make predictions on new data (loadmodel). 

I.e. When building a new ML model:
```
pdf2nlp -> mlpipe
```
When evaluating a saved ML model on new data:
```
pdf2nlp -> loadmodel
```