# Project Based Exam 2

### Name : Pranathi Nalluri

### Student Id : 16301706

### Team : 2

### Class Id : 5

## Part 3

### Spark Streaming Task : Perform Word-Count on Twitter Streaming Data (any topic) using Spark.

**Getting data from twitter to stream**

* Take the twitter developer account access and add the access keys pass them to requests_oauthlib.OAuth1

* Define to functions one to get the twitter data and one to send the data to spark

* Initialize the Socket and bind with IP and port number

* Get the response from the getting_tweets() function and pass it to the tweets_spark(res, conn) along with the connection value we get

* In getting_tweets() we give the url and what data to get using query_data, get the response and pass further

* In tweets_spark(res, conn) we iterate through the response data passed and pass the text from the tweets to the tcp connection.

![](https://user-images.githubusercontent.com/60241219/88605917-e794e280-d040-11ea-92d9-e4d4688b3aaf.PNG)

![](https://user-images.githubusercontent.com/60241219/88605919-e794e280-d040-11ea-9616-5afd53cc0e18.PNG)



**Wordcount for the streaming data**

* Initialize the spark and streaming context, Get the stream data from the socket with IP and port number

* Split the data using the space as delimiter and map the words with key and value

* We have defined two functions one to get the aggregate count of each word and next for rdd processing

* So first we get the aggregate count of the words and them pass it to rdd processing

* In RDD processing we convert RDD to row RDD and create a table with the dataframe

* Write a sql query to get the the words and word count from the table

* Display the table and run this for evary 5secs of stream data

![](https://user-images.githubusercontent.com/60241219/88605920-e82d7900-d040-11ea-8709-200dfeadc846.PNG)

![](https://user-images.githubusercontent.com/60241219/88605921-e82d7900-d040-11ea-9211-ec56fd7ec599.PNG)


## Output:

### Twitter streaming data

![](https://user-images.githubusercontent.com/60241219/88606300-eca66180-d041-11ea-9d15-00e3d71ac511.PNG)

### Word counts after streaming

![](https://user-images.githubusercontent.com/60241219/88605906-e5cb1f00-d040-11ea-877d-5734e2671f74.PNG)

![](https://user-images.githubusercontent.com/60241219/88605907-e663b580-d040-11ea-9b61-82e15e249095.PNG)

![](https://user-images.githubusercontent.com/60241219/88605908-e663b580-d040-11ea-82de-bf6d4800ea56.PNG)

![](https://user-images.githubusercontent.com/60241219/88605910-e663b580-d040-11ea-8030-74e6bbc374e8.PNG)

![](https://user-images.githubusercontent.com/60241219/88605911-e6fc4c00-d040-11ea-8876-ee79fba0dec5.PNG)

![](https://user-images.githubusercontent.com/60241219/88605912-e6fc4c00-d040-11ea-85d5-48383bfe1607.PNG)

![](https://user-images.githubusercontent.com/60241219/88605913-e6fc4c00-d040-11ea-86a6-6dc1ef6b66d4.PNG)

![](https://user-images.githubusercontent.com/60241219/88605914-e6fc4c00-d040-11ea-983c-70ba0ab75b4f.PNG)

![](https://user-images.githubusercontent.com/60241219/88605915-e794e280-d040-11ea-8513-00c446c0269c.PNG)

![](https://user-images.githubusercontent.com/60241219/88605916-e794e280-d040-11ea-861b-523b62fadb13.PNG)

## Remaining Part of Project

### Please find the contributions of other team members from these links

Part 1(25%) - [Ravindhar Reddy Chennapareddy - Class Id -10](https://github.com/chravi414/BDP/wiki/Exam-2)

Part 2(25%) - [Anmisha Brahmadevara- Class Id: 14](https://github.com/anmisha25/bdpexam2/wiki)

Part 4(25%) - [Sowmya Reddy Katukuri - Class Id: 2](https://github.com/sowmyareddy14/BDP-EXAM-2/wiki/Exam-2)

[Source code](https://github.com/Pranathi-07/BDP-ICP1/tree/master/Exam2)

# Part-5

### Idea of the work done

The basic idea is to Implement hadoop mapreduce and run MapReduce job on Apache Spark, perform different queries on dataframes in spark, perform wordcount on spark streaming data and application of algorithms on spark graphs with the given datasets.

### Usage in today’s World

By implementing the spark mapreduce on facebook mutual friends we can reduce the effort of calculating as the data changes every second, By applying the spark queries on the dataframes we can get different patterns on the data and about the data, while performing the wordcount on the text data of the twitter we know the trending subject or the trending topics around the world.

### My part of Work

I worked on streaming the twitter data and wordcount for the data

Got the twitter developer account access to get the keys for implemetation. Using those keys we have passed the authentication and got the twitter data and stream the data using socket. Collecting the data from the stream, split and map the words. pass the pairs of words to the aggregate function to add them to the previous count and convert the To row RDD's. Save it as a temporary table and write a sql query to gwt the words and its count.

### Challenges faced

No major challenges faced but little struggle while converting the RDD to row RDD's and the querying

### Integrations

While integrating as we have different parts of the project we have a common git repository to commit all the parts of the code
