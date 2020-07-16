# ICP11

## 1.Spark Streamingusing Log File Generator:

* Spark Streaming using log file generator. Use the instructions in the slides

* Using the text file create 30 log files to run the streaming 

* open the file and read the lines into a variable 

* Run the while loop to create log files 

![](https://user-images.githubusercontent.com/60241219/87623128-4e81d580-c6ea-11ea-8f60-f9064e5fb5d8.PNG)

* In the streaming we first import  and initialize the sparkcontext

* Now import the streaming context and send the spark context as the parameter

* Get all the lines from the log file using the streaming context

* Map and reduce them by key values  and print the output

![](https://user-images.githubusercontent.com/60241219/87623122-4b86e500-c6ea-11ea-9533-964856dde1dc.PNG)

Run both the files simultaneously 

![](https://user-images.githubusercontent.com/60241219/87623120-4b86e500-c6ea-11ea-8f5b-e7cffdb9eb90.PNG)

![](https://user-images.githubusercontent.com/60241219/87623114-49bd2180-c6ea-11ea-8724-d34e406a30c6.PNG)

**output:**

![](https://user-images.githubusercontent.com/60241219/87623119-4aee4e80-c6ea-11ea-86c8-46105ccecc4d.PNG)

## 2.Spark Streamingfor TCP Socket:

Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

* Write a sparksocket.py to write the message 

* Create socket on port and Start listening on socket

* Wait for client and Receive data from client

![](https://user-images.githubusercontent.com/60241219/87623126-4de93f00-c6ea-11ea-8e4e-4bd63cdf75ae.PNG)

* In the streaming file Create a local StreamingContext with two working thread and batch interval of 1 second

* Create a DStream that will connect to localhost port given 

* Split each line into words

* Count each word in each batch

* Print the first ten elements of each RDD generated in this DStream to the console

![](https://user-images.githubusercontent.com/60241219/87623123-4b86e500-c6ea-11ea-9977-48d40568747f.PNG)

**Input:**

![](https://user-images.githubusercontent.com/60241219/87623124-4d50a880-c6ea-11ea-8c42-50a22faa0fb8.PNG)

**Output:**

![](https://user-images.githubusercontent.com/60241219/87623125-4de93f00-c6ea-11ea-8139-ab3489de3cc2.PNG)
