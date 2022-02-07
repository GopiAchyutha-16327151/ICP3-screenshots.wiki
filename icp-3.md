# Welcome to the ICP3

# ICP 3 Documentation (Triplet Extraction) 

**Description**: The ICP-3 (Triplet extraction) is taking the data of our won choice and making the operations based on the data by using INFROMATION EXTRACTION : Triplet extraction
**Objective** : The object of this ICP is at the end to know how to read the data and perform the rerquired operation and extract the information that is required(Triplet Extraction)
**Design/Implementation** : 
1) We have to import the required library files.
""
!python -m spacy download en_core_web_sm
import spacy
""
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Code%20and%20ouyput%20screenshots/Libraries.PNG) 
 

2) After importing the LIbraries, We have loaded the "en_core_web_sm" using spacy and we have taken the text of our own and we have sent the text into the spacy .load variable and we have done the POS which will give us dep and POS.
 ""nlp = spacy.load('en_core_web_sm')
text="This is simple sentence to do triplet extraction. Gopi is eating apple"
doc=nlp(text)

for token in doc:
  print(token.text,'-->',token.dep_,'-->',token.pos_)""
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Code%20and%20ouyput%20screenshots/converting%20text%20in%20POS%20and%20DEP.PNG)
 

3) Now we are going the perform TRIPLET Extarction using two types :
*DEP
*POS
**4)DEP :---**
Here we have taken the DEP output as the pattern and we have done for loop to get the patter that is given as condition
""
for token1 in doc:
  if (token1.dep_=='nsubj'):
    print(token1.text, '-->', token1.dep_)
    #DOBJ
  elif (token1.dep_=='dobj'):
    print(token1.text, '-->', token1.dep_)
    #AUX
  elif (token1.dep_=='aux'):
    print(token1.text, '-->', token1.dep_)
""
 ![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Code%20and%20ouyput%20screenshots/triplet%20extraction%20based%20of%20DEP.PNG)

**5) POS :-**
  Here we have taken the POS output as the pattern and we have done for loop to get the patter that is given as condition
""for token1 in doc:
  if (token1.pos_=='NOUN'):
    print(token1.text, '-->', token1.pos_)
    #DOBJ
  elif (token1.pos_=='VERB'):
    print(token1.text, '-->', token1.pos_)
    #AUX
  elif (token1.pos_=='PART'):
    print(token1.text, '-->', token1.pos_)
""
 
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Code%20and%20ouyput%20screenshots/converting%20text%20in%20POS%20and%20DEP.PNG)

6) Video Link:
https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Triplet.mp4
[ICP-3 Triplet extraction](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Triplet.mp4)


F. Conclusion :
1) In this ICP I have learned how to read the data from the text and we have done the triplet extraction

