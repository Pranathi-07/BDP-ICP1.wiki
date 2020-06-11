# Frequency of words using  Mapreduce

1. We create a java project and class named wordcount and add the required binaries.

2. In Mapper class we take the input file perform tokenization of string using StringTokenizer, and saves the string as key and values it one.

3. In Reducer class we take the key and vales as the input, sum the values of each key and save to the result set. 

4. Export the project into jar file and copy the input file to hdfs

![](https://user-images.githubusercontent.com/60241219/84344102-88057500-ab6f-11ea-9a87-0020037b67c6.PNG)

5. Run the command with input and output : hadoop jar /home/cloudera/WordCount.jar WordCount input/sample.txt output

6. Result will be stored in hdfs as below

![](https://user-images.githubusercontent.com/60241219/84344112-8d62bf80-ab6f-11ea-9e16-e2ab8a6f2432.PNG)

#  frequency of words starting with 'a'

In Mapper class we use method to filter the strings which is startsWith('a')

![](https://user-images.githubusercontent.com/60241219/84344106-8b006580-ab6f-11ea-9e2c-9ad43d6072a7.PNG)

Export the project into jar and run the jar file which results as below

![](https://user-images.githubusercontent.com/60241219/84344117-8fc51980-ab6f-11ea-8c8f-ad0b23aab3a4.PNG)

Source code and ouput files are add to the Github code



