## ICP 3 Documentation (Word Net Extraction) 

**Description**: The ICP-3 (Word Net Extraction) is taking the word and making the given tasks and find the relation between them.
**Objective **: The object of this ICP is at the end to know how to perform the below task using the wordnet
**1.Hyponym (a more specific concept)**
**2.Hypernym (a more general concept)**
**3.Meronym (denotes a part of something)**
**4.Holonym (denotes a membership to something)**
**5.Entailment (denotes how verbs are involved)**

**Design/Implementation **: 
1) We have to import the required library files.
""
# Import the required libraries
import nltk
nltk.download('all')
from nltk.corpus import wordnet"" 
 
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Code%20and%20output%20screenshots/libraries.PNG)

2) After importing the LIbraries, We are going to perform the below tasks given
1.Hyponym (a more specific concept)
2.Hypernym (a more general concept)
3.Meronym (denotes a part of something)
4.Holonym (denotes a membership to something)
5.Entailment (denotes how verbs are involved)
**Hypernyms and Hyponyms**
A Hyponym is a type of Synset that has been modified for a specific purpose instead of a generic Synset. In terms of inheritance, it is similar to the concept of a “child class".
Hypernyms exist in several shapes and sizes, but the Synset is the most popular. The terms hyponym and hypernym are opposed. A Synset’s hypernyms are returned in the form of an array of numbers.
"**For example, the words ‘banana’ and ‘mango’ are hyponyms for the word ‘fruit’. In this case, they are more specific concepts of the word ‘fruit’. Furthermore, the term “fruit” is a hypernym for the words “banana” and “mango” because it refers to the general idea of fruits."**
**Meronyms and Holonyms**
Meronyms and Holonyms create a part-to-whole relationship.
The Meronym  represents the half, whereas the Holonym represents the whole. As you can see, the Meronym and Holonym both refer to the same thing, but in different ways.
**"For example, the word ‘bedroom’ is a Meronym for home. This is because the bedroom is considered a component of the house. Likewise, the nose, eyes, and mouth are Meronyms for the face."**
**Entailments**
An entailment is similar to an insinuation, a conclusion that can only be derived from something even though it is not specifically expressed.
""
# lets use word paint as an exqmple
syns = wordnet.synsets("good")

# An example of a synset:
print(syns[0].name())
print('\n')
# Just the word:
print(syns[0].lemmas()[0].name())
print('\n')

# Definition of that first synset:
print(syns[0].definition())
print('\n')
# Examples of the word in use in sentences:
print(syns[0].examples())
print('\n')

# Hyponym, Hypernym, Meronym, Holonym, Entailment using wordnet using word

Hyponym = []
Hypernym = []
Holonym  = []
Meronym = []
Entailment = []


for syn in wordnet.synsets("eclipse"):
    for l in syn.lemmas():
       Hyponym.append(l.name())

for syn in wordnet.synsets("overshadow"):
    for l in syn.lemmas():
       Hypernym.append(l.name()) 

   
#Meronyms and Holonyms create a part-to-whole relationship.
for syn in wordnet.synsets("face"):
    for l in syn.lemmas():
       Holonym.append(l.name())

for syn in wordnet.synsets("front"):
    for l in syn.lemmas():
       Meronym.append(l.name())  

for syn in wordnet.synsets("eat"):
    for l in syn.lemmas():
       Entailment.append(l.name())
        

print('The Hyponym of eclipse are: ')
print(set(Hyponym))
print('\n')

print('The Hypernym of overshadow are: ')
print(set(Hypernym))
print('\n')

print('The Holonym of face are: ')
print(set(Holonym))
print('\n')

print('The Meronym of front are: ')
print(set(Meronym))
print('\n')

print('The Entailment of eat are: ')
print(set(Entailment))
print('\n')

![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Code%20and%20output%20screenshots/code%20for%20given%20task.PNG)
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Code%20and%20output%20screenshots/code%20for%20given%20task%202.PNG)
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Code%20and%20output%20screenshots/code%20for%20given%20task%203.PNG)
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Code%20and%20output%20screenshots/code%20for%20given%20task%204.PNG)
 
6) Video Link:
https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/video1595331824.mp4
[Video for wordnet](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/video1595331824.mp4)
 

F. Conclusion :
1) In this ICP I have learned how to get the Hyponym, Hypernym, Meronym, Holonym, Entailment using wordnet using word and their relations