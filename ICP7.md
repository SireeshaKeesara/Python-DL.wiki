# **Name : Sireesha Keesara**
# **Class Id : 14**
## Objectives
 * Extract the following web URL text using BeautifulSoup from https://en.wikipedia.org/wiki/Google 
 * Save it in input.txt
 * Apply Tokenization, Stemming, Lemmatization, POS, Trigram and Named Entity Recognition on input.txt
 * Change the Classifier to KNeighborsClassifier and see how accuracy changes in the given source code.
 * Change the tfidf vectorizer to use bigram and see how the accuracy changes. TfidfVectorizer(ngram_range=(1,2))
 * Put argument stop_words='english' and see how accuracy changes

## Source Code
 * Import the required packages beautiful soup and requests
 * Request the URL
 * Parse the webpage with the html parser
 * Extract the text by specifying the class mw-parser-output
 * Get the text and write into the input.txt file 

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp7/screenshots/1.code.PNG)

## Output

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp7/screenshots/1.PNG)

## Source Code
 Apply NLP Techniques on input.txt

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp7/screenshots/nlp.code1.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp7/screenshots/nlp.code2.PNG)

## Output

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp7/screenshots/nlp.output1.PNG)

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp7/screenshots/nlp.output2.PNG)

## Source Code
## TDIDF
 * Import the necessary packages required
 * Fetch the train and test data set of 20newsgroups from the sci-kit learn
 * Convert the collection of raw documents from train dataset to a matrix of TF-IDF features with the help of 
   TfidfVectorizer
 * Convert it normally, with bigram and stop words with "English".
 * Initialize the Knn classifier
 * After converting fit the train data with the Knn Classifier
 * Now predict the values on the test data which is present in the 20newsgroups
 * Calculate the accuracy scores with the true test data and the predicted values.
 * Repeat the process with other 2 vectors and check the accuracies. 

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp7/screenshots/4.code.PNG)

## Output

![](https://github.com/SireeshaKeesara/Python-DL/blob/master/icp7/screenshots/4.PNG)


