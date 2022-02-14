# Welcome to the ICP4

# ICP 4 Documentation 

**Description**: The ICP-4 is taking the data present in the CSV file by using the PYSPARK and read the CSV file using the data frames and apply the required operations and actions
**Objective** : The object of this ICP is at the end to know how to read the data and perform the rerquired operation and extract the information that is required and perform the actions.
**Design/Implementation** : 
1) Setting up PySpark in Colab
Spark is written in the Scala programming language and requires the Java Virtual Machine (JVM) to run. Therefore, our first task is to download Java.
""
!sudo apt-get update
!apt-get install openjdk-8-jdk-headless -qq > /dev/null""
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/setting%20pyspark%20in%20colab.PNG) 
 

2) After importing the LIbraries, Next we will install Apache Spark 3.0.1 with Hadoop 2.7.
 ""!wget -q https://downloads.apache.org/spark/spark-3.0.3/spark-3.0.3-bin-hadoop3.2.tgz""
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/installing%20apache%20pyspark.PNG)
 

3) Now, we just need to unzip that folder :
""
!tar xf spark-3.0.3-bin-hadoop3.2.tgz
""
 ![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/unzipping%20the%20folder.PNG)
4)Next  thing that we need to install and that is the findspark library. It will locate Spark on the system and import it as a regular library
"!pip install -q findspark
!pip install pyspark==3.0.2"
 
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/Installing%20pyspark%20library.PNG)

5) Now that we have installed all the necessary dependencies in Colab, it is time to set the environment path. This will enable us to run Pyspark in the Colab environment.
"import os
os.environ["JAVA_HOME"] = "/usr/lib/jvm/java-8-openjdk-amd64"
os.environ["SPARK_HOME"] =  "/content/spark-3.0.3-bin-hadoop3.2""
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/necessary%20dependecies%20in%20colab.PNG)

7) We need to locate Spark in the system. For that, we import findspark and use the findspark.init() method..
"import findspark
findspark.init()""
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/need%20to%20locate%20spark%20in%20the%20ssystem.PNG)

8) If you want to know the location where Spark is installed, use findspark.find().
"findspark.find()""
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/findspark.PNG)


9) You can give a name to the session using appName() and add some configurations with config() if you wish.
"from pyspark.sql import SparkSession
spark = SparkSession.builder\
        .master("local")\
        .appName("Colab")\
        .config('spark.ui.port', '4050')\
        .getOrCreate()
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/spark%20session.PNG)

10) Finally, print the SparkSession variable.
""spark"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/spark%20session%20variable.PNG)

11) we need to load the dataset. We will use the read.csv module. The inferSchema parameter provided will enable Spark to automatically determine the data type for each column but it has to go over the data once. If you don’t want that to happen, then you can instead provide the schema explicitly in the schema parameter.
""df = spark.read.csv("/content/data.csv", header=True, inferSchema= True)
df.printSchema()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/infer%20schema.PNG)

12) Next we are going to show the table format of the data.csv file
""df.show(5, truncate=False)
df.count()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/show%20count.PNG)

13) If you didn't set inderShema to True, here is what is happening to the type. There are all in string.
""df_string = spark.read.csv("/content/data.csv", header=True, inferSchema=  False)
df_string.printSchema()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/infer%20schema.PNG)

14) Now we can perform the operations and show the distinct elements
""df.distinct().show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/distinct.PNG)

15) Now we are going to perform dropping of the gender from the csv file
""df.drop('gender').show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/dropping%20of%20gender.PNG)

16) Now we are going to perform To drop duplicates from the selected column
""df2=df.dropDuplicates(['gender']).show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/dropping%20ths%20duplicates.PNG)

17) Next we are going to perform To print the first value and the selected value of the data.csv
""df3=df.head()
print(df3)
print("\n")

df4=df.tail(5)
print(df4)""
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/first%20value%20and%20selected%20value.PNG)

18) The next operation is too show the maximum value in the table
"df.agg({"MonthlyCharges":"max"}).show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/max.PNG)
19)The next operation is too show the minimum value in the table
"df.agg({"TotalCharges":"mean"}).show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/mean.PNG)
20)The next operation Create a multi-dimensional rollup for the current DataFrame usingthe specified columns
"df.rollup("gender",df.tenure).count().orderBy("gender","tenure").show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/rollup.PNG)
21)The next operation is Return the first num elements as given range
"df.take(4)"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/take.PNG)
22)The next operation is too show the minimum value in the table
"df.agg({"TotalCharges":"mean"}).show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/mean.PNG)

## ### D)Screen shots of code and Data analysis tasks
1) Now we are going to perform dropping of the gender from the csv file
""df.drop('gender').show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/dropping%20of%20gender.PNG)

2) Now we are going to perform To drop duplicates from the selected column
""df2=df.dropDuplicates(['gender']).show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/dropping%20ths%20duplicates.PNG)

3) Next we are going to perform To print the first value and the selected value of the data.csv
""df3=df.head()
print(df3)
print("\n")

df4=df.tail(5)
print(df4)""
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/first%20value%20and%20selected%20value.PNG)

4) The next operation is too show the maximum value in the table
"df.agg({"MonthlyCharges":"max"}).show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/max.PNG)
5)The next operation is too show the minimum value in the table
"df.agg({"TotalCharges":"mean"}).show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/mean.PNG)
6)The next operation Create a multi-dimensional rollup for the current DataFrame usingthe specified columns
"df.rollup("gender",df.tenure).count().orderBy("gender","tenure").show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/rollup.PNG)
7)The next operation is Return the first num elements as given range
"df.take(4)"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/take.PNG)
8)The next operation is too show the minimum value in the table
"df.agg({"TotalCharges":"mean"}).show()"
![](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/Totall%20screenshot%20of%20code%20and%20output/mean.PNG)

E) Video :
[ICP -4 Explanation video](https://github.com/GopiAchyutha-16327151/ICP3-screenshots/blob/main/video1514934656.mp4)


F. Conclusion :
1) In this ICP 4 I have learned how to read the data from the CSV file, using the pyspark and perform the dataframes operation
