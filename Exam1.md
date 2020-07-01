# TeamID: 2

# Pranathi Nalluri-5


## Objective:

_ProblemStatement1:_

Find out what are the top 5 categories with maximum number of videos uploaded.

_Load the data file to hdfs:_
 
![](https://user-images.githubusercontent.com/60241219/86291383-84846d00-bbb4-11ea-94eb-498c4566d394.PNG)

![](https://user-images.githubusercontent.com/60241219/86291389-85b59a00-bbb4-11ea-8198-a8cfc4bc20e0.PNG)
 

## Map:

Extending the Mapper default class

Declare variable to store the category of videos in youtube

Override the map method to run for every line
 
set the column 4 as category 

The key will be category of the video

Value would be 1 for each key

![](https://user-images.githubusercontent.com/60241219/86291392-85b59a00-bbb4-11ea-89ff-a399d20bd330.PNG)
 
## Reduce:

extends the default Reducer class 

Reduce method will run for each key

store the sum of all the values for each key into an interger variable.

we are storing and calculating the sum of the values.

To get the total number of records.

![](https://user-images.githubusercontent.com/60241219/86291393-85b59a00-bbb4-11ea-9a73-71121b9e3fdc.PNG)
 
## Main class :

In this we define the configuration, job, Mapper & Reducer classes and also the format of the input and output classes.
 
![](https://user-images.githubusercontent.com/60241219/86291390-85b59a00-bbb4-11ea-8e9c-c20aad8f3398.PNG)

Executing the jar file in Hadoop:
 
![](https://user-images.githubusercontent.com/60241219/86291384-84846d00-bbb4-11ea-85e8-b52bbde6d489.PNG)

## Output:

We get the output of all the categories  and their uploads count 
 
![](https://user-images.githubusercontent.com/60241219/86291385-851d0380-bbb4-11ea-89f4-03b692e4031f.PNG)

We filter the data using the head and sort commands in hdfs

![](https://user-images.githubusercontent.com/60241219/86291386-851d0380-bbb4-11ea-883a-675ea473e495.PNG)

## Part 4:

**Idea of your project**

The idea of the project is to learn and implement the mapreduce and its workings on the given data like Facebook Friends list, Youtube dataset analysis, work on Zomato dataset and query it using Hive and Solr.

**usage of the project**

Facebook shows the mutual friends list between two friends and it gets updated based on the increasing connections between users becomes easy by implementing Mapreduce.On youtube users can upload videos of different categories we can know which categoriy of videos are more uploaded,watched and rated highest to process recommendations.We can know Different patterns on the data by querying the zomato dataset provided.

**Portion of the project I worked on**

I have worked on the problem 2 

Implementing Mapreduce on youtube data set to Display top 5 categories videos based on uploads.There will be different videos uploaded by users which are divided into categories used for recommending the videos on users interest.

**Challenges Faced:**

There are no much challenges faced while implementing Mapreduce but was unable to perform sort in mapreduce.So, we have used dort and head commands of hadoop to get top 5 catogeries.

**Integrations:**

we worked on the individual parts of the project so there is no scope for intergration.


## Team:

# Ravindra Reddy chennapareddy -10 

# Sowmya Reddy Katukuri-2

# Anmisha Brahmadevara-14

**wiki links of the team**

https://github.com/chravi414/BDP/wiki/BDP-Exam1

https://github.com/sowmyareddy14/BDP-HADOOP-PROJECT/wiki/Hadoop-project

https://github.com/anmisha25/bdpexam/wiki

source code git hub:

https://github.com/Pranathi-07/BDP-Exam 
