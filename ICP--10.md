1)Description:
In this ICP, we are going to learn about how to perform the semantic operations with the given data set. We are going to change the values accordingly and perform the task to know the difference between them

2)Objective:
The main purpose of this icp is to know, how to chnage the hyperparameter values and perform the tasks to know the changes happening in the result.

3)Design/Implementation : 

1)	Now we are going to import the required packages 
The packages required to perform the execution are imported incliding various libraries
“” import pandas as pd
import numpy as np
import seaborn as sns
import re
import string
from string import punctuation
import nltk
from nltk.corpus import stopwords
nltk.download('stopwords')

import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.feature_extraction.text import TfidfTransformer

import tensorflow as tf
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Activation, Dropout
from tensorflow.keras.callbacks import EarlyStopping “”

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/1.%20import%20packages.JPG)

2)	Now we are going to download and read the dataset
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/2.%20Download%20and%20read%20the%20dataset.JPG)


3. Drop the unnecessary columns and calculate the polarity
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/3.%20Drop%20unnnecessary%20columns%20and%20calculate%20polarity.JPG)

4.Plot the rating visualization graph and polarity rating graph.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/4.%20Plot%20rating%20visualization%20and%20polarity%20rating.JPG)


5. Processing the data and setting the sample size for Positive reviews
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/5.%20Data%20preprocessing%20sample%20size.JPG)

6. The number of samples for neutral and negative reviews is less as compared to positive reviews we use sampling method using pandas to allow the same sample to be repeated more than once
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/6.%20Sample%20negative%20and%20neutral%20samples.JPG)

7. Text Preprocessing
Cleaning of the text is done by removing punctuation and stop words and create a new column named review consisiting of the cleaned review text andf then we visulaize text review with polarity rating

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/7.%20Text%20Preprocessing.JPG)


8. Apply one hot encoding and splitting the dataset into training and testing datasets to train the model. The split is done into 70:30 ratio, 70 % of the dataset will be used to train the model and 30% to test the model.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/8.%20One%20hot%20encoding%20and%20splitting%20the%20dataset%20test%20and%20train.JPG)

9. Build a deep model layer and add different layers
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/8.%20Building%20Deep%20learning%20Model.JPG)

10. AFter creating the model we fit the model on our testing dataset to check the accuracy of the model, the batch size is kept as 256 and number of epochs 100.
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/10.%20Fit%20and%20evaluate%20the%20model.JPG)


11. Evaluation of the model
To evaluate the accuracy of the model we use model_score displaying the test accuracy which is 91.7%
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/11.%20Prediction.JPG)


4)Screen shots of code and Data analysis tasks:

Change the following hyper parameters in the source code and compare your results with the original model:
Change the train/test ratio and compare your findings with original train/test split. Explain why you are observing these changes (if any).

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/8.%20One%20hot%20encoding%20and%20splitting%20the%20dataset%20test%20and%20train.JPG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/1st%20set%20of%20parameters/3.%20Test%20size.JPG)
![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/2rd%20set%20of%20parameters/3.%20Train%20test%20split.JPG)

Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/8.%20Building%20Deep%20learning%20Model.JPG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/1st%20set%20of%20parameters/4.%20add%20layers.JPG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/2rd%20set%20of%20parameters/4.%20Layers%20and%20dropout.JPG)

Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.

![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/8.%20Building%20Deep%20learning%20Model.JPG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/1st%20set%20of%20parameters/4.%20add%20layers.JPG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/2rd%20set%20of%20parameters/4.%20Layers%20and%20dropout.JPG)


Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model.

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/5.%20Data%20preprocessing%20sample%20size.JPG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/2rd%20set%20of%20parameters/1.%20Reduce%20sample%20size.JPG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/1st%20set%20of%20parameters/1.%20Sampling%20size.JPG)


Change the batch size and report the difference in model performance if any

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Question1/10.%20Fit%20and%20evaluate%20the%20model.JPG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/1st%20set%20of%20parameters/5.%20Fit%20the%20model.JPG)

![]( https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/2rd%20set%20of%20parameters/5.%20Batch%20size.JPG)

f) Report all the changes into a tabular form for easy comparison.

[Comparsion of hyper parameters](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/comparision%20of%20tables.xlsx)


5) Video Link:
[ICP-10](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Video/ICP-10.mp4)

6) Conclusion
We have learned how to read the data from input file, and we also seen the steps for performing the tasks and know the results for the items in the dataset.







