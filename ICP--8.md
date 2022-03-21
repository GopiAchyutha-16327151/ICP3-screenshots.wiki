# Welcome to the ICP8

# ICP 8 Documentation

**Description**: The ICP-8 is about making the triplet extraction with the three input files using the triplet extraction and  using the protégé and creating the classes, subclasses and relations between them and using the WebVowl to visualize the family Ontology
**Objective** : The object of this ICP is at the end to know how create the classes, sub classes and relations between them
**Design/Implementation** : 
1) To perform the triplet extraction we have to imprt the required libraries
!python -m spacy download en_core_web_sm
import spacy
!pip install textacy
import textacy

![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/installation%20of%20required%20libraries.PNG)
 

2) Now after installing the libraries we are going to read the input files and perform the required operation
# reading input files
f = open('input2.txt', 'r')
# loading en_core_web_sm model
nlp = spacy.load("en_core_web_sm")
doc = nlp(f.read())
for token in doc:
    print(token.text,'-->',token.dep_,'-->',token.pos_)
f.close()

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/reading%20input%20file%20and%20printing%20output.PNG) 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/reading2nd%20input%20file.PNG) 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/3rd%20input%20file.PNG) 

3)Now we are going to perform triplet extratction and we are going to find the subject, verb and object

tuples_list = []
#extracting triplet using textacy library
tuples = textacy.extract.subject_verb_object_triples(doc)
tuples_to_list = list(tuples)
if tuples_to_list != []:
    tuples_list.append(tuples_to_list)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/Extracting%20triplets.PNG)


4)Now we are going to perform the for loop and going to get all the subject, verb and object from the files
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/printing%20triplets.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/printing%202%20tuples.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/3rd%20tuple%20printing.PNG)

5) We must install the protégé into our system, We have to unzip the file and we have to open the protégé application.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/screenshots/installation.PNG)
 

6) Now after installing all the files and when we open the postage the window looks as below.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/screenshots/window.PNG) 
7)Now we have to create the subclasses so we have to open the entities in the protégé and we can see the classes, Object properties, Data Properties, Annotation, Datatypes and individuals.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/screenshots/entities.PNG)

8)Now we have to create the required classes as per the out put of triplet extraction
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/ontology%20screenshot%20of%20classes.PNG)

9)Now we have to create Object properties 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/object%20property.PNG)
10)Now we are going to show the visualization of the Ontology created using the web site and we have to upload the ontology and the visualization of the ontology is as below
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/webowl1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/webowl2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/3rd%20visualization.PNG)




4)Screenshots of the Code as per the ICP.
1) To perform the triplet extraction we have to imprt the required libraries
!python -m spacy download en_core_web_sm
import spacy
!pip install textacy
import textacy
.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/installation%20of%20required%20libraries.PNG)
 

2) Now after installing the libraries we are going to read the input files and perform the required operation
# reading input files
f = open('input2.txt', 'r')
# loading en_core_web_sm model
nlp = spacy.load("en_core_web_sm")
doc = nlp(f.read())
for token in doc:
    print(token.text,'-->',token.dep_,'-->',token.pos_)
f.close()

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/reading%20input%20file%20and%20printing%20output.PNG) 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/reading2nd%20input%20file.PNG) 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/3rd%20input%20file.PNG) 

3)Now we are going to perform triplet extratction and we are going to find the subject, verb and object

tuples_list = []
#extracting triplet using textacy library
tuples = textacy.extract.subject_verb_object_triples(doc)
tuples_to_list = list(tuples)
if tuples_to_list != []:
    tuples_list.append(tuples_to_list)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/Extracting%20triplets.PNG)


4)Now we are going to perform the for loop and going to get all the subject, verb and object from the files
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/printing%20triplets.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/printing%202%20tuples.PNG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/3rd%20tuple%20printing.PNG)

5) We must install the protégé into our system, We have to unzip the file and we have to open the protégé application.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/screenshots/installation.PNG)
 

6) Now after installing all the files and when we open the postage the window looks as below.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/screenshots/window.PNG) 
7)Now we have to create the subclasses so we have to open the entities in the protégé and we can see the classes, Object properties, Data Properties, Annotation, Datatypes and individuals.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/screenshots/entities.PNG)

8)Now we have to create the required classes as per the out put of triplet extraction
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/ontology%20screenshot%20of%20classes.PNG)

9)Now we have to create Object properties 
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/object%20property.PNG)
10)Now we are going to show the visualization of the Ontology created using the web site and we have to upload the ontology and the visualization of the ontology is as below
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/webowl1.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/webowl2.PNG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/3rd%20visualization.PNG)



5) Video Link:
[ICP-8](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/totall%20screenshot/icp-8.mp4)

F. Conclusion :
1) In this ICP I have learned how to read the data from the text and we have done the triplet extraction

