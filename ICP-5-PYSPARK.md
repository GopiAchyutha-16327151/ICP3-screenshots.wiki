# Welcome to the ICP5

# ICP 5 Documentation (PYSPARK) 

**Description**: The ICP-5 is reading the data from the text file by taking the DATA from BLOG or NEWAPAPER and making the operations based on the data by using PYSPARK
**Objective** : The object of this ICP is at the end to know how to read the data from the text file and perform the required operation to get the top 10 IDF and DF  words using the INPUT, Lemmatized input, N-GRAM BASED INPUT
**Design/Implementation** : 
1) We must install the required library files.
""
!pip install pyspark
""
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/pyspark%20install.PNG) 
 

2) Now as given in the ICP now we have to read the 5 text files and use the textfiles for comparisoion to find the top 10 TF and IDF words.
 “”with open("/content/textfile1.txt","r+") as t1:
    doc1 = t1.read()
with open("/content/textfile2.txt","r+") as t2:
    doc2 = t2.read()
with open("/content/textfile3.txt","r+") as t3:
    doc3 = t3.read()
with open("/content/textfile4.txt","r+") as t4:
    doc4 = t4.read()
with open("/content/textfile5.txt","r+") as t5:
    doc5 = t5.read()
# Read all 5 txt files which contains news articles
documents = [doc1,doc2,doc3,doc4,doc5]
””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/reading%20the%20text%20files.PNG)
 

3) Now we are going the perform the task 1 that is to find the top 10 TF-IDF words for the above input
* Here we are using the sklearn features to perform the ICP and we have also used the pandas file and we have performed the IDF and TF and find the top 10 words.
""
from sklearn.feature_extraction.text import TfidfVectorizer
import pandas as pd

# using sklearn library which has inbuilt Tfidf vectorizer class which can generate tfidf for given corpus
vect = TfidfVectorizer()
#created TfidfVectorizer object
tfidf_matrix = vect.fit_transform(documents)
#passed list of documents or corpus to obt method fit_transform
df = pd.DataFrame(tfidf_matrix.toarray(), columns = vect.get_feature_names())
# converted method output to panda data frame 
pd.set_option('display.max_columns', 20)

df.loc['Total'] = df.sum() # adding row to value total

#filtering values of words whos tfidf is greater than 0.3
print (df.T.sort_values('Total', ascending=True).tail(10).T)
""
 ![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20words.PNG)

**4) Now we are going the perform the task 2 that is to find the Top 10 TF-IDF words for the lemmatized input

  Here we are going to use nttk.stem and import the WordNetLemmatizer we have performed the IDF and TF and find the top 10 words.

""import nltk;nltk.download('punkt');nltk.download('wordnet')
from nltk.stem import WordNetLemmatizer
lemmatizer = WordNetLemmatizer()

words1 = nltk.word_tokenize(doc1)
words2 = nltk.word_tokenize(doc2)
words3 = nltk.word_tokenize(doc3)
words4 = nltk.word_tokenize(doc4)
words5 = nltk.word_tokenize(doc5)

lemmatized_document1 = ' '.join([lemmatizer.lemmatize(w) for w in words1])
lemmatized_document2 = ' '.join([lemmatizer.lemmatize(w) for w in words2])
lemmatized_document3 = ' '.join([lemmatizer.lemmatize(w) for w in words3])
lemmatized_document4 = ' '.join([lemmatizer.lemmatize(w) for w in words4])
lemmatized_document5 = ' '.join([lemmatizer.lemmatize(w) for w in words5])

documents = [lemmatized_document1,lemmatized_document2,lemmatized_document3,lemmatized_document4,lemmatized_document5]

# using sklearn library which has inbuilt Tfidf vectorizer class which can generate tfidf for given corpus
vect = TfidfVectorizer()
#created TfidfVectorizer object
tfidf_matrix = vect.fit_transform(documents)
#passed list of documents or corpus to obt method fit_transform
df = pd.DataFrame(tfidf_matrix.toarray(), columns = vect.get_feature_names())
# converted method output to panda data frame 

df.loc['Total'] = df.sum() # adding row to value total

print (df.T.sort_values('Total', ascending=True).tail(10).T)

    ""
 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20lemm1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20lemm2.PNG)


**6) Now we are going the perform the task 3 that is to find the Top 10 TF-IDF words for the n-gram based input.

  Here we are going to function first to split the input and use .JOIN function to join the DOCS.

""def ngrams(input, n):
    input = input.split(' ')
    output = []
    for i in range(len(input)-n+1):
        output.append(input[i:i+n])
    return output

ngram_doc1 = ' '.join([' '.join(x) for x in ngrams(doc1, 3)])
ngram_doc2 = ' '.join([' '.join(x) for x in ngrams(doc2, 3)])
ngram_doc3 = ' '.join([' '.join(x) for x in ngrams(doc3, 3)])
ngram_doc4 = ' '.join([' '.join(x) for x in ngrams(doc4, 3)])
ngram_doc5 = ' '.join([' '.join(x) for x in ngrams(doc5, 3)])

# documents = [ngram_doc1,ngram_doc2,ngram_doc3,ngram_doc4,ngram_doc5]

documents = [doc1,doc2,doc3,doc4,doc5]

# using sklearn library which has inbuilt Tfidf vectorizer class which can generate tfidf for given corpus
vect = TfidfVectorizer( ngram_range=(3,3)) # TfidfVectorizer has inbuilt ngram kwarg which show tfidf for ngrams
#created TfidfVectorizer object
tfidf_matrix = vect.fit_transform(documents)
#passed list of documents or corpus to obt method fit_transform
df = pd.DataFrame(tfidf_matrix.toarray(), columns = vect.get_feature_names())
# converted method output to panda data frame 

df.loc['Total'] = df.sum() # adding row to value total

print (df.T.sort_values('Total', ascending=True).tail(10).T)
    ""
 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20ngrams1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20ngrams2.PNG)
TASK-B
1)	Now we are going to perform the tokenizer for the words. Now we are going to im[ort the required PYSOARK libararies.
“from __future__ import print_function
from pyspark import SparkConf, SparkContext
from pyspark.ml.feature import HashingTF, IDF, Tokenizer
from pyspark.sql import SparkSession
from pyspark.ml.feature import NGram
from pyspark.ml.feature import Word2Vec
# creating spark session
spark = SparkSession.builder.appName("TfIdf Example").getOrCreate()

documentData = spark.createDataFrame([
        (0.0, doc1),
        (0.1, doc2),
        (0.2, doc3),
        (0.3, doc4),
        (0.5, doc5)
    ], ["label", "document"])

# creating tokens/words from the sentence data
tokenizer = Tokenizer(inputCol="document", outputCol="words")
wordsData = tokenizer.transform(documentData)
print (documentData)
wordsData.show()
”
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/reading%20data%20task%202.PNG)

1)	Now we are going to perform the tokenizer for the words. Now we are going to im[ort the required PYSOARK libararies.
“from __future__ import print_function
from pyspark import SparkConf, SparkContext
from pyspark.ml.feature import HashingTF, IDF, Tokenizer
from pyspark.sql import SparkSession
from pyspark.ml.feature import NGram
from pyspark.ml.feature import Word2Vec
# creating spark session
spark = SparkSession.builder.appName("TfIdf Example").getOrCreate()

documentData = spark.createDataFrame([
        (0.0, doc1),
        (0.1, doc2),
        (0.2, doc3),
        (0.3, doc4),
        (0.5, doc5)
    ], ["label", "document"])

# creating tokens/words from the sentence data
tokenizer = Tokenizer(inputCol="document", outputCol="words")
wordsData = tokenizer.transform(documentData)
print (documentData)
wordsData.show()
”
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/reading%20data%20task%202.PNG)

2)	Now we are going the perform the task of find the words for top 10 words without trying NLP

“”# applying tf on the words data
hashingTF = HashingTF(inputCol="words", outputCol="rawFeatures", numFeatures=200)
tf = hashingTF.transform(wordsData)
# alternatively, CountVectorizer can also be used to get term frequency vectors
# calculating the IDF
tf.cache()
idf = IDF(inputCol="rawFeatures", outputCol="features")
idf = idf.fit(tf)
tfidf = idf.transform(tf)
#displaying the results
tfidf.select("label", "features").show()

print("TF-IDF without NLP:")
for each in tfidf.collect():
    print(each)
    print(each['rawFeatures'])
spark.stop()

””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20wothout%20nlp1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20wothout%20nlp2.PNG)

3)	Now we are going the perform the task of find the words for top 10 words with trying lemmatization

“”import nltk;nltk.download('punkt');nltk.download('wordnet')
from nltk.stem import WordNetLemmatizer
lemmatizer = WordNetLemmatizer()

words1 = nltk.word_tokenize(doc1)
words2 = nltk.word_tokenize(doc2)
words3 = nltk.word_tokenize(doc3)
words4 = nltk.word_tokenize(doc4)
words5 = nltk.word_tokenize(doc5)

lemmatized_document1 = ' '.join([lemmatizer.lemmatize(w) for w in words1])
lemmatized_document2 = ' '.join([lemmatizer.lemmatize(w) for w in words2])
lemmatized_document3 = ' '.join([lemmatizer.lemmatize(w) for w in words3])
lemmatized_document4 = ' '.join([lemmatizer.lemmatize(w) for w in words4])
lemmatized_document5 = ' '.join([lemmatizer.lemmatize(w) for w in words5])

### lemmatizing words from 5 input docs same as previos task

# creating spark session
spark = SparkSession.builder.appName("TfIdf Example").getOrCreate()

documentData = spark.createDataFrame([
        (0.0, lemmatized_document1),
        (0.1, lemmatized_document2),
        (0.2, lemmatized_document3),
        (0.3, lemmatized_document4),
        (0.5, lemmatized_document5)
    ], ["label", "document"])

# creating tokens/words from the sentence data
tokenizer = Tokenizer(inputCol="document", outputCol="words")
wordsData = tokenizer.transform(documentData)
print (documentData)
wordsData.show()

# applying tf on the words data
hashingTF = HashingTF(inputCol="words", outputCol="rawFeatures", numFeatures=200)
tf = hashingTF.transform(wordsData)
# alternatively, CountVectorizer can also be used to get term frequency vectors
# calculating the IDF
tf.cache()
idf = IDF(inputCol="rawFeatures", outputCol="features")
idf = idf.fit(tf)
tfidf = idf.transform(tf)
#displaying the results
tfidf.select("label", "features").show()

print("TF-IDF with Lemmatization:")
for each in tfidf.collect():
    print(each)
    print(each['rawFeatures'])
spark.stop()


””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20lemmitization%201.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20wothout%20nlp2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20lemmitization%203.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20lemmitization%204.PNG)

4)	Now we are going the perform the task of find the words for top 10 words with trying N-GRAMS

“”spark = SparkSession.builder.appName("TfIdf Example").getOrCreate()

documentData = spark.createDataFrame([
        (0.0, doc1.split(' ')),
        (0.1, doc2.split(' ')),
        (0.2, doc3.split(' ')),
        (0.3, doc4.split(' ')),
        (0.5, doc5.split(' '))
    ], ["label", "document"])

ngram = NGram(n=2, inputCol="document", outputCol="ngrams")

ngramDataFrame = ngram.transform(documentData)

# applying tf on the words data
hashingTF = HashingTF(inputCol="ngrams", outputCol="rawFeatures", numFeatures=200)
tf = hashingTF.transform(ngramDataFrame)
# alternatively, CountVectorizer can also be used to get term frequency vectors
# calculating the IDF
tf.cache()
idf = IDF(inputCol="rawFeatures", outputCol="features")
idf = idf.fit(tf)
tfidf = idf.transform(tf)
#displaying the results
tfidf.select("label", "features").show()

print("TF-IDF with ngram:")
for each in tfidf.collect():
    print(each)
    print(each['rawFeatures'])
spark.stop()
””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20n%20grams%201.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20n%20grams%202.PNG)

5)	Now we are going the perform the task of find the highest cosine similarity values between the words that we got from the top 10 words.
“”
spark3 = SparkSession.builder.appName("Word2Vec Example").getOrCreate()

documentDF = spark3.read.text("/content/textfile1.txt")
documentDF1 = spark3.read.text("/content/textfile2.txt")
documentDF2 = spark3.read.text("/content/textfile3.txt")
documentDF3 = spark3.read.text("/content/textfile4.txt")
documentDF4 = spark3.read.text("/content/textfile5.txt")

documentDF.selectExpr("split(value, ' ') as\
value").show(4,False)

documentDF1.selectExpr("split(value, ' ') as\
value").show(4,False)

documentDF2.selectExpr("split(value, ' ') as\
value").show(4,False)

documentDF3.selectExpr("split(value, ' ') as\
value").show(4,False)

documentDF4.selectExpr("split(value, ' ') as\
value").show(4,False)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData = tokenizer1.transform(documentDF)
print(wordsData)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData1 = tokenizer1.transform(documentDF1)
print(wordsData1)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData2 = tokenizer1.transform(documentDF2)
print(wordsData2)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData3 = tokenizer1.transform(documentDF3)
print(wordsData3)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData4 = tokenizer1.transform(documentDF4)
print(wordsData4)

wordsData.show()
wordsData1.show()
wordsData2.show()
wordsData3.show()
wordsData4.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model1 = word2Vec.fit(wordsData)
result = model1.transform(wordsData)
result.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model2 = word2Vec.fit(wordsData1)
result = model2.transform(wordsData1)
result.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model3 = word2Vec.fit(wordsData2)
result = model3.transform(wordsData2)
result.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model4 = word2Vec.fit(wordsData3)
result = model4.transform(wordsData3)
result.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model5 = word2Vec.fit(wordsData4)
result = model5.transform(wordsData4)
result.show()

synonyms = model1.findSynonyms("care", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

synonyms = model2.findSynonyms("our", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

synonyms = model3.findSynonyms("you", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

synonyms = model4.findSynonyms("for", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

synonyms = model5.findSynonyms("hospital", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

””

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values3.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values4.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values5.PNG)

![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/cosine%20values%201.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/cosine%20values%202.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/cosine%20value3.PNG)
 

## d.Screen shots of code and Data analysis tasks

1) We must install the required library files.
""
!pip install pyspark
""
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/pyspark%20install.PNG) 
 

2) Now as given in the ICP now we have to read the 5 text files and use the textfiles for comparisoion to find the top 10 TF and IDF words.
 “”with open("/content/textfile1.txt","r+") as t1:
    doc1 = t1.read()
with open("/content/textfile2.txt","r+") as t2:
    doc2 = t2.read()
with open("/content/textfile3.txt","r+") as t3:
    doc3 = t3.read()
with open("/content/textfile4.txt","r+") as t4:
    doc4 = t4.read()
with open("/content/textfile5.txt","r+") as t5:
    doc5 = t5.read()
# Read all 5 txt files which contains news articles
documents = [doc1,doc2,doc3,doc4,doc5]
””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/reading%20the%20text%20files.PNG)
 

3) Now we are going the perform the task 1 that is to find the top 10 TF-IDF words for the above input
* Here we are using the sklearn features to perform the ICP and we have also used the pandas file and we have performed the IDF and TF and find the top 10 words.
""
from sklearn.feature_extraction.text import TfidfVectorizer
import pandas as pd

# using sklearn library which has inbuilt Tfidf vectorizer class which can generate tfidf for given corpus
vect = TfidfVectorizer()
#created TfidfVectorizer object
tfidf_matrix = vect.fit_transform(documents)
#passed list of documents or corpus to obt method fit_transform
df = pd.DataFrame(tfidf_matrix.toarray(), columns = vect.get_feature_names())
# converted method output to panda data frame 
pd.set_option('display.max_columns', 20)

df.loc['Total'] = df.sum() # adding row to value total

#filtering values of words whos tfidf is greater than 0.3
print (df.T.sort_values('Total', ascending=True).tail(10).T)
""
 ![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20words.PNG)

**4) Now we are going the perform the task 2 that is to find the Top 10 TF-IDF words for the lemmatized input

  Here we are going to use nttk.stem and import the WordNetLemmatizer we have performed the IDF and TF and find the top 10 words.

""import nltk;nltk.download('punkt');nltk.download('wordnet')
from nltk.stem import WordNetLemmatizer
lemmatizer = WordNetLemmatizer()

words1 = nltk.word_tokenize(doc1)
words2 = nltk.word_tokenize(doc2)
words3 = nltk.word_tokenize(doc3)
words4 = nltk.word_tokenize(doc4)
words5 = nltk.word_tokenize(doc5)

lemmatized_document1 = ' '.join([lemmatizer.lemmatize(w) for w in words1])
lemmatized_document2 = ' '.join([lemmatizer.lemmatize(w) for w in words2])
lemmatized_document3 = ' '.join([lemmatizer.lemmatize(w) for w in words3])
lemmatized_document4 = ' '.join([lemmatizer.lemmatize(w) for w in words4])
lemmatized_document5 = ' '.join([lemmatizer.lemmatize(w) for w in words5])

documents = [lemmatized_document1,lemmatized_document2,lemmatized_document3,lemmatized_document4,lemmatized_document5]

# using sklearn library which has inbuilt Tfidf vectorizer class which can generate tfidf for given corpus
vect = TfidfVectorizer()
#created TfidfVectorizer object
tfidf_matrix = vect.fit_transform(documents)
#passed list of documents or corpus to obt method fit_transform
df = pd.DataFrame(tfidf_matrix.toarray(), columns = vect.get_feature_names())
# converted method output to panda data frame 

df.loc['Total'] = df.sum() # adding row to value total

print (df.T.sort_values('Total', ascending=True).tail(10).T)

    ""
 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20lemm1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20lemm2.PNG)


**6) Now we are going the perform the task 3 that is to find the Top 10 TF-IDF words for the n-gram based input.

  Here we are going to function first to split the input and use .JOIN function to join the DOCS.

""def ngrams(input, n):
    input = input.split(' ')
    output = []
    for i in range(len(input)-n+1):
        output.append(input[i:i+n])
    return output

ngram_doc1 = ' '.join([' '.join(x) for x in ngrams(doc1, 3)])
ngram_doc2 = ' '.join([' '.join(x) for x in ngrams(doc2, 3)])
ngram_doc3 = ' '.join([' '.join(x) for x in ngrams(doc3, 3)])
ngram_doc4 = ' '.join([' '.join(x) for x in ngrams(doc4, 3)])
ngram_doc5 = ' '.join([' '.join(x) for x in ngrams(doc5, 3)])

# documents = [ngram_doc1,ngram_doc2,ngram_doc3,ngram_doc4,ngram_doc5]

documents = [doc1,doc2,doc3,doc4,doc5]

# using sklearn library which has inbuilt Tfidf vectorizer class which can generate tfidf for given corpus
vect = TfidfVectorizer( ngram_range=(3,3)) # TfidfVectorizer has inbuilt ngram kwarg which show tfidf for ngrams
#created TfidfVectorizer object
tfidf_matrix = vect.fit_transform(documents)
#passed list of documents or corpus to obt method fit_transform
df = pd.DataFrame(tfidf_matrix.toarray(), columns = vect.get_feature_names())
# converted method output to panda data frame 

df.loc['Total'] = df.sum() # adding row to value total

print (df.T.sort_values('Total', ascending=True).tail(10).T)
    ""
 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20ngrams1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/top%2010%20IDF%20ngrams2.PNG)
TASK-B
1)	Now we are going to perform the tokenizer for the words. Now we are going to im[ort the required PYSOARK libararies.
“from __future__ import print_function
from pyspark import SparkConf, SparkContext
from pyspark.ml.feature import HashingTF, IDF, Tokenizer
from pyspark.sql import SparkSession
from pyspark.ml.feature import NGram
from pyspark.ml.feature import Word2Vec
# creating spark session
spark = SparkSession.builder.appName("TfIdf Example").getOrCreate()

documentData = spark.createDataFrame([
        (0.0, doc1),
        (0.1, doc2),
        (0.2, doc3),
        (0.3, doc4),
        (0.5, doc5)
    ], ["label", "document"])

# creating tokens/words from the sentence data
tokenizer = Tokenizer(inputCol="document", outputCol="words")
wordsData = tokenizer.transform(documentData)
print (documentData)
wordsData.show()
”
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/reading%20data%20task%202.PNG)

1)	Now we are going to perform the tokenizer for the words. Now we are going to im[ort the required PYSOARK libararies.
“from __future__ import print_function
from pyspark import SparkConf, SparkContext
from pyspark.ml.feature import HashingTF, IDF, Tokenizer
from pyspark.sql import SparkSession
from pyspark.ml.feature import NGram
from pyspark.ml.feature import Word2Vec
# creating spark session
spark = SparkSession.builder.appName("TfIdf Example").getOrCreate()

documentData = spark.createDataFrame([
        (0.0, doc1),
        (0.1, doc2),
        (0.2, doc3),
        (0.3, doc4),
        (0.5, doc5)
    ], ["label", "document"])

# creating tokens/words from the sentence data
tokenizer = Tokenizer(inputCol="document", outputCol="words")
wordsData = tokenizer.transform(documentData)
print (documentData)
wordsData.show()
”
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/reading%20data%20task%202.PNG)

2)	Now we are going the perform the task of find the words for top 10 words without trying NLP

“”# applying tf on the words data
hashingTF = HashingTF(inputCol="words", outputCol="rawFeatures", numFeatures=200)
tf = hashingTF.transform(wordsData)
# alternatively, CountVectorizer can also be used to get term frequency vectors
# calculating the IDF
tf.cache()
idf = IDF(inputCol="rawFeatures", outputCol="features")
idf = idf.fit(tf)
tfidf = idf.transform(tf)
#displaying the results
tfidf.select("label", "features").show()

print("TF-IDF without NLP:")
for each in tfidf.collect():
    print(each)
    print(each['rawFeatures'])
spark.stop()

””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20wothout%20nlp1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20wothout%20nlp2.PNG)

3)	Now we are going the perform the task of find the words for top 10 words with trying lemmatization

“”import nltk;nltk.download('punkt');nltk.download('wordnet')
from nltk.stem import WordNetLemmatizer
lemmatizer = WordNetLemmatizer()

words1 = nltk.word_tokenize(doc1)
words2 = nltk.word_tokenize(doc2)
words3 = nltk.word_tokenize(doc3)
words4 = nltk.word_tokenize(doc4)
words5 = nltk.word_tokenize(doc5)

lemmatized_document1 = ' '.join([lemmatizer.lemmatize(w) for w in words1])
lemmatized_document2 = ' '.join([lemmatizer.lemmatize(w) for w in words2])
lemmatized_document3 = ' '.join([lemmatizer.lemmatize(w) for w in words3])
lemmatized_document4 = ' '.join([lemmatizer.lemmatize(w) for w in words4])
lemmatized_document5 = ' '.join([lemmatizer.lemmatize(w) for w in words5])

### lemmatizing words from 5 input docs same as previos task

# creating spark session
spark = SparkSession.builder.appName("TfIdf Example").getOrCreate()

documentData = spark.createDataFrame([
        (0.0, lemmatized_document1),
        (0.1, lemmatized_document2),
        (0.2, lemmatized_document3),
        (0.3, lemmatized_document4),
        (0.5, lemmatized_document5)
    ], ["label", "document"])

# creating tokens/words from the sentence data
tokenizer = Tokenizer(inputCol="document", outputCol="words")
wordsData = tokenizer.transform(documentData)
print (documentData)
wordsData.show()

# applying tf on the words data
hashingTF = HashingTF(inputCol="words", outputCol="rawFeatures", numFeatures=200)
tf = hashingTF.transform(wordsData)
# alternatively, CountVectorizer can also be used to get term frequency vectors
# calculating the IDF
tf.cache()
idf = IDF(inputCol="rawFeatures", outputCol="features")
idf = idf.fit(tf)
tfidf = idf.transform(tf)
#displaying the results
tfidf.select("label", "features").show()

print("TF-IDF with Lemmatization:")
for each in tfidf.collect():
    print(each)
    print(each['rawFeatures'])
spark.stop()


””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20lemmitization%201.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20wothout%20nlp2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20lemmitization%203.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20lemmitization%204.PNG)

4)	Now we are going the perform the task of find the words for top 10 words with trying N-GRAMS

“”spark = SparkSession.builder.appName("TfIdf Example").getOrCreate()

documentData = spark.createDataFrame([
        (0.0, doc1.split(' ')),
        (0.1, doc2.split(' ')),
        (0.2, doc3.split(' ')),
        (0.3, doc4.split(' ')),
        (0.5, doc5.split(' '))
    ], ["label", "document"])

ngram = NGram(n=2, inputCol="document", outputCol="ngrams")

ngramDataFrame = ngram.transform(documentData)

# applying tf on the words data
hashingTF = HashingTF(inputCol="ngrams", outputCol="rawFeatures", numFeatures=200)
tf = hashingTF.transform(ngramDataFrame)
# alternatively, CountVectorizer can also be used to get term frequency vectors
# calculating the IDF
tf.cache()
idf = IDF(inputCol="rawFeatures", outputCol="features")
idf = idf.fit(tf)
tfidf = idf.transform(tf)
#displaying the results
tfidf.select("label", "features").show()

print("TF-IDF with ngram:")
for each in tfidf.collect():
    print(each)
    print(each['rawFeatures'])
spark.stop()
””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20n%20grams%201.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/try%20with%20n%20grams%202.PNG)

5)	Now we are going the perform the task of find the highest cosine similarity values between the words that we got from the top 10 words.
“”
spark3 = SparkSession.builder.appName("Word2Vec Example").getOrCreate()

documentDF = spark3.read.text("/content/textfile1.txt")
documentDF1 = spark3.read.text("/content/textfile2.txt")
documentDF2 = spark3.read.text("/content/textfile3.txt")
documentDF3 = spark3.read.text("/content/textfile4.txt")
documentDF4 = spark3.read.text("/content/textfile5.txt")

documentDF.selectExpr("split(value, ' ') as\
value").show(4,False)

documentDF1.selectExpr("split(value, ' ') as\
value").show(4,False)

documentDF2.selectExpr("split(value, ' ') as\
value").show(4,False)

documentDF3.selectExpr("split(value, ' ') as\
value").show(4,False)

documentDF4.selectExpr("split(value, ' ') as\
value").show(4,False)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData = tokenizer1.transform(documentDF)
print(wordsData)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData1 = tokenizer1.transform(documentDF1)
print(wordsData1)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData2 = tokenizer1.transform(documentDF2)
print(wordsData2)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData3 = tokenizer1.transform(documentDF3)
print(wordsData3)

tokenizer1 = Tokenizer(inputCol="value", outputCol="words")
wordsData4 = tokenizer1.transform(documentDF4)
print(wordsData4)

wordsData.show()
wordsData1.show()
wordsData2.show()
wordsData3.show()
wordsData4.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model1 = word2Vec.fit(wordsData)
result = model1.transform(wordsData)
result.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model2 = word2Vec.fit(wordsData1)
result = model2.transform(wordsData1)
result.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model3 = word2Vec.fit(wordsData2)
result = model3.transform(wordsData2)
result.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model4 = word2Vec.fit(wordsData3)
result = model4.transform(wordsData3)
result.show()

word2Vec = Word2Vec(vectorSize=3, minCount=0, inputCol="words", outputCol="result")
model5 = word2Vec.fit(wordsData4)
result = model5.transform(wordsData4)
result.show()

synonyms = model1.findSynonyms("care", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

synonyms = model2.findSynonyms("our", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

synonyms = model3.findSynonyms("you", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

synonyms = model4.findSynonyms("for", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

synonyms = model5.findSynonyms("hospital", 5)   # its okay for certain words , real bad for others\n",
synonyms.show(5)

””


![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values3.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values4.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/to%20find%20highest%20cosine%20values5.PNG)

![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/cosine%20values%201.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/cosine%20values%202.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/ICP%205%20total%20code/cosine%20value3.PNG)
 
6) Video Link:
https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Triplet.mp4
[ICP-3 Triplet extraction](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Triplet.mp4)


F. Conclusion :
1) In this ICP I have learned how to read the data from the text and we have done the triplet extraction

