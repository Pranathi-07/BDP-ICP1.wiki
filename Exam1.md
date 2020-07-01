# TeamID: 2

# Ravindra Reddy chennapareddy -10 

# Pranathi Nalluri-5

# Sowmya Reddy Katukuri-2

# Anmisha Brahmadevara-14


## Objective:

_ProblemStatement1:_

Find out what are the top 5 categories with maximum number of videos uploaded.

_Load the data file to hdfs:_
 
![](https://user-images.githubusercontent.com/60241219/86291383-84846d00-bbb4-11ea-94eb-498c4566d394.PNG)

![](https://user-images.githubusercontent.com/60241219/86291389-85b59a00-bbb4-11ea-8198-a8cfc4bc20e0.PNG)
 

## Map:

In mapper we take the input data set the column 4 as category 

The key will be category of the video

Value would be 1 for each key

![](https://user-images.githubusercontent.com/60241219/86291392-85b59a00-bbb4-11ea-89ff-a399d20bd330.PNG)
 
## Reduce:

In reduce phase we count the values for each category and sum it 

To get the total number of records.

![](https://user-images.githubusercontent.com/60241219/86291393-85b59a00-bbb4-11ea-9a73-71121b9e3fdc.PNG)
 
## Main class :
 
![](https://user-images.githubusercontent.com/60241219/86291390-85b59a00-bbb4-11ea-8e9c-c20aad8f3398.PNG)

Executing the jar file in Hadoop:
 
![](https://user-images.githubusercontent.com/60241219/86291384-84846d00-bbb4-11ea-85e8-b52bbde6d489.PNG)

## Output:

We get the output as categories  and uploads count as the key values 
 
![](https://user-images.githubusercontent.com/60241219/86291385-851d0380-bbb4-11ea-89f4-03b692e4031f.PNG)

We filter the data using the head and sort commands in hdfs

![](https://user-images.githubusercontent.com/60241219/86291386-851d0380-bbb4-11ea-883a-675ea473e495.PNG)


