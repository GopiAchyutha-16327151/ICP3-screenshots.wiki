# Welcome to the ICP6

# ICP 6 Documentation 

**Description**: The ICP-6 is reading the data from the .CSV file by taking the DATA from “Reviews”
**Objective** : The object of this ICP is at the end to know how to read the data from the CSV file and perform the required operation by considering the HYPERPARAMETERS of any 3 from ldamodel
And see the difference between them by running the code (Minimum of 7 times) with different values given in the HYPERPARAMETERS
**Design/Implementation** : 
1) We must install the required library files.
""
!pip install pyLDAvis
""
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/pyldavis%20install.PNG) 
 

2) Now we have to upload the .CSV file and read the required libraries to perform the operations
”” import re
import string
import nltk
nltk.download('stopwords')
nltk.download('punkt')
from gensim import corpora, models, similarities
from nltk.corpus import stopwords
from nltk.stem.porter import PorterStemmer
import pandas as pd
import numpy as np
import time
import gensim
!pip install --upgrade gensim
!pip install pyldavis==3.2
import pyLDAvis.gensim
from gensim.models import CoherenceModel “

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/installing%20the%20required%20libraries.PNG)
 
3)  Now we are going to read the CSV file using pandas and know the head values from the CSV file, Type of the file and shape of the FILE.
""
#read the csv file with amazon reviews
reviews_df=pd.read_csv('/content/reviews.csv',error_bad_lines=False)
print(reviews_df.head(6))
print("----------")
print(reviews_df.dtypes)
print("----------")
print(reviews_df.shape)

""
 ![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/reading%20the%20CSV%20files.PNG)

4) Now we are going to define the function and clean the data and make them into lowercase.
  

""def initial_clean(text):
    """
    Function to clean text-remove punctuations, lowercase text etc.
    """
    text = re.sub("[^a-zA-Z ]", "", text)
    text = text.lower()  # lower case text
    text = nltk.word_tokenize(text)
    return (text)

    ""
 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/initial%20clean%20of%20the%20text.PNG)


5) Now we are going to add some more stop words that does not convey much meaning in terms reviews feel free to extend or reduce the list.

""stop_words = stopwords.words('english')
# adding some more stop words that doesn't convey much meaning in terms of reviews feel free to extend or reduce this list
stop_words.extend(['news', 'say','use', 'not', 'would', 'say', 'could', '_', 'be', 'know', 
                   'good', 'go', 'get', 'do','took','time','year',
                 'done', 'try', 'many', 'some','nice', 'thank', 'think', 'see', 'rather',
                  'easy', 'easily', 'lot', 'lack', 'make', 'want', 'seem', 'run', 'need', 
                   'even', 'right', 'line','even', 'also', 'may', 'take', 'come',
                   'new','said', 'like','people'])

""
 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/adding%20some%20more%20stopwords.PNG)

7)Now we are going to perform the POSTERSTEMMER
“stemmer = PorterStemmer()
def stem_words(text):
    """
    Function to stem words
    """
    try:
        text = [stemmer.stem(word) for word in text]
        text = [word for word in text if len(word) > 1] # no single letter words
    except IndexError:
        pass

    return text
”
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/applying%20stemmer.PNG)

8) Now we are going to perform the time to clean the tokenized words
“
t1 = time.time()
reviews_df['tokenized_reviews'] = reviews_df['Reviews'].apply(apply_all)
t2 = time.time()
print("Time to clean and tokenize", len(reviews_df), "reviews:", (t2-t1)/60, "min") #Time to clean and tokenize 3209 reviews: 0.21254388093948365 min

print('\n')
print("reviews with their respective tokenize version:" )
print(reviews_df.head(5))
”
https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/time%20interval%20to%20clean%20the%20text.PNG)

9)	Now we are going the perform the task to create the Gensim dictionary from the tokenized data


#LDA
#Create a Gensim dictionary from the tokenized data
tokenized = reviews_df['tokenized_reviews']
#Creating term dictionary of corpus, where each unique term is assigned an index.
dictionary = corpora.Dictionary(tokenized)
#Filter terms which occurs in less than 1 review and more than 80% of the reviews.
dictionary.filter_extremes(no_below=1, no_above=0.8)
#convert the dictionary to a bag of words corpus
corpus = [dictionary.doc2bow(tokens) for tokens in tokenized]
print(corpus[:1])

print([[(dictionary[id], freq) for id, freq in cp] for cp in corpus[:1]])

””

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/gensim%20dictionary.PNG)

10)	Now we are going the perform the task 
a.	Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters). Note once you picked the 3 hyperparameters you need to use them for all the other runs but only need to change the values. 
b.	Find the coherence score and record it.
c.	show your pyLDAvis visualization.

“”#LDA
ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 8, id2word=dictionary, passes=8, 
                                           alpha=1, eta=0.40)
#saving the model
ldamodel.save('model_combined.gensim')
topics = ldamodel.print_topics(num_words=5)
print('\n')
print("Now printing the topics and their composition")
print("This output shows the Topic-Words matrix for the 7 topics created and the 4 words within each topic")
for topic in topics:
   print(topic)

””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%201%20st%20one.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%202nd%20one.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%203rd%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%203rd%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%204th%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%204th%20one-2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%205th%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%205th%20one-2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%206th%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%206th%20one-2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%207th%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%207th%20one-2.PNG)
•	Coherence values for all the runs

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%201st%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%202nd%20parameter.PNG) 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%203rd%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%204th%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%205th%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%206th%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%207th%20parameter.PNG)
•	Similarities values value for all the runs
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20first%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20second%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20third%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20fourt%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20fifth%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20sixth%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20seventh%20parameter.PNG)

•	Visualization for all the runs
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%201st%20one.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%202nd%20one-1.PNG
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%202nd%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%203rd%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%203rd%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%204th%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%204th%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%205th%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%205th%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%206th%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%206th%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%207th%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%207th%20one-2.PNG)


3) Write down the coherence scores,  the 3 hyperparameters and their values, and compare them with each other and with the base line source code values (coherence score = 0.423).

•	The coherence score for each run is as below
o	 Coherence Score:  0.3892310862024415
o	Coherence Score:  0.43235386153527855
o	Coherence Score:  0.41153186153522664
o	Coherence Score:  0.41871961535226648
o	Coherence Score:  0.41190790506352367
o	Coherence Score:  0.415971427083969285
o	Coherence Score:  0.378382511384576412
o	
By comparing with the base code COHERENCE (coherence score = 0.423).

The 3 hyperparameters and their values :

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 7, id2word=dictionary, passes=8, alpha='auto', eta='auto')

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 5, id2word=dictionary, passes=8, alpha=0.63, eta='auto')

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 7, id2word=dictionary, passes=8, alpha=0.63, eta=0.63)

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 6, id2word=dictionary, passes=8, alpha='auto', eta=0.63)

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 4, id2word=dictionary, passes=8, alpha=0.34, eta=0.63)

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 5, id2word=dictionary, passes=8,alpha=0.72, eta=0.40)

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 8, id2word=dictionary, passes=8, alpha=1.1, eta=0.40)


4) Justify your selection of 3 hyperparameters and their respective values in each of these runs. 

•	As per the documentation present in the LDA model I have considered the three hyperparameters as num_topics, alpha, eta
o	num_topics (int, optional) – The number of requested latent topics to be extracted from the training corpus
o	alpha ({float, numpy.ndarray of float, list of float, str}, optional) –
•	scalar for a symmetric prior over document-topic distribution,
•	1D array of length equal to num_topics to denote an asymmetric user defined prior for each topic.
•	’symmetric’: (default) Uses a fixed symmetric prior of 1.0 / num_topics,
•	’asymmetric’: Uses a fixed normalized asymmetric prior of 1.0 / (topic_index + sqrt(num_topics)),
•	’auto’: Learns an asymmetric prior from the corpus (not available if distributed==True).

o	eta ({float, numpy.ndarray of float, list of float, str}, optional) –
	scalar for a symmetric prior over topic-word distribution,
	1D array of length equal to num_words to denote an asymmetric user defined prior for each word,
	matrix of shape (num_topics, num_words) to assign a probability for each word-topic combination.
	’symmetric’: (default) Uses a fixed symmetric prior of 1.0 / num_topics,
	’auto’: Learns an asymmetric prior from the corpus.
•	From the above words I have considered as one value as AUTO, and remaining values as numeric.



5) In your opinion, for each of these 3 hyperparameters what is the best value and why ?  

In my opinion the best value is 
“ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 7, id2word=dictionary, passes=8, alpha=0.63, eta=0.63)”

Because as consider as the BASE coherence the value the hyperparameters is nearer to the coherence score = 0.423

5)Screen shots of code and Data analysis tasks : 
10)	Now we are going the perform the task 
a.	Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters). Note once you picked the 3 hyperparameters you need to use them for all the other runs but only need to change the values. 
b.	Find the coherence score and record it.
c.	show your pyLDAvis visualization.

“”#LDA
ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 8, id2word=dictionary, passes=8, 
                                           alpha=1, eta=0.40)
#saving the model
ldamodel.save('model_combined.gensim')
topics = ldamodel.print_topics(num_words=5)
print('\n')
print("Now printing the topics and their composition")
print("This output shows the Topic-Words matrix for the 7 topics created and the 4 words within each topic")
for topic in topics:
   print(topic)

””
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%201%20st%20one.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%202nd%20one.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%203rd%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%203rd%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%204th%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%204th%20one-2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%205th%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%205th%20one-2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%206th%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%206th%20one-2.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%207th%20one-1.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/LDA%20hyper%20parameters%20for%207th%20one-2.PNG)
•	Coherence values for all the runs

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%201st%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%202nd%20parameter.PNG) 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%203rd%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%204th%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%205th%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%206th%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/coherence%20for%20the%207th%20parameter.PNG)
•	Similarities values value for all the runs
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20first%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20second%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20third%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20fourt%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20fifth%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20sixth%20parameter.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/similarity%20for%20the%20seventh%20parameter.PNG)

•	Visualization for all the runs
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%201st%20one.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%202nd%20one-1.PNG
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%202nd%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%203rd%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%203rd%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%204th%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%204th%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%205th%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%205th%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%206th%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%206th%20one-2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%207th%20one-1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screen%20shots/visualization%20topic%20for%207th%20one-2.PNG)


3) Write down the coherence scores,  the 3 hyperparameters and their values, and compare them with each other and with the base line source code values (coherence score = 0.423).

•	The coherence score for each run is as below
o	 Coherence Score:  0.3892310862024415
o	Coherence Score:  0.43235386153527855
o	Coherence Score:  0.41153186153522664
o	Coherence Score:  0.41871961535226648
o	Coherence Score:  0.41190790506352367
o	Coherence Score:  0.415971427083969285
o	Coherence Score:  0.378382511384576412
o	
By comparing with the base code COHERENCE (coherence score = 0.423).

The 3 hyperparameters and their values :

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 7, id2word=dictionary, passes=8, alpha='auto', eta='auto')

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 5, id2word=dictionary, passes=8, alpha=0.63, eta='auto')

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 7, id2word=dictionary, passes=8, alpha=0.63, eta=0.63)

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 6, id2word=dictionary, passes=8, alpha='auto', eta=0.63)

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 4, id2word=dictionary, passes=8, alpha=0.34, eta=0.63)

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 5, id2word=dictionary, passes=8,alpha=0.72, eta=0.40)

ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 8, id2word=dictionary, passes=8, alpha=1.1, eta=0.40)


4) Justify your selection of 3 hyperparameters and their respective values in each of these runs. 

•	As per the documentation present in the LDA model I have considered the three hyperparameters as num_topics, alpha, eta
o	num_topics (int, optional) – The number of requested latent topics to be extracted from the training corpus
o	alpha ({float, numpy.ndarray of float, list of float, str}, optional) –
•	scalar for a symmetric prior over document-topic distribution,
•	1D array of length equal to num_topics to denote an asymmetric user defined prior for each topic.
•	’symmetric’: (default) Uses a fixed symmetric prior of 1.0 / num_topics,
•	’asymmetric’: Uses a fixed normalized asymmetric prior of 1.0 / (topic_index + sqrt(num_topics)),
•	’auto’: Learns an asymmetric prior from the corpus (not available if distributed==True).

o	eta ({float, numpy.ndarray of float, list of float, str}, optional) –
	scalar for a symmetric prior over topic-word distribution,
	1D array of length equal to num_words to denote an asymmetric user defined prior for each word,
	matrix of shape (num_topics, num_words) to assign a probability for each word-topic combination.
	’symmetric’: (default) Uses a fixed symmetric prior of 1.0 / num_topics,
	’auto’: Learns an asymmetric prior from the corpus.
•	From the above words I have considered as one value as AUTO, and remaining values as numeric.



5) In your opinion, for each of these 3 hyperparameters what is the best value and why ?  

In my opinion the best value is 
“ldamodel = gensim.models.ldamodel.LdaModel(corpus, num_topics = 7, id2word=dictionary, passes=8, alpha=0.63, eta=0.63)”

Because as consider as the BASE coherence the value the hyperparameters is nearer to the coherence score = 0.423



6) Video Link:
https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Triplet.mp4
[ICP-3 Triplet extraction](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Triplet.mp4)


F. Conclusion :
1) In this ICP I have learned how to read the data from the text and we have done the triplet extraction

