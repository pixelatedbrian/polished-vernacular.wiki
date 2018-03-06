For the first run at this problem a simple logistic regression was done with the the train and test corpusal being processed through the tfidfvectorizer.  Then then scoring metric (ROC AUC for each class) was measured and logged.

The optimal value for this simple setup was between 25,000 and 50,000 words.

![](https://github.com/pixelatedbrian/polished-vernacular/blob/master/imgs/tfidfvectorizing_values.png)

First 5 models were simply logistic regression with larger tfidfvectorizer feature sizes

model 0: 5k, model 1: 10k, model 2: 25k, model 3: 50k, model 4: 75k, model 5: 100k

model 6: same as models 0-5 but with 50k tfidf and lemmatization added