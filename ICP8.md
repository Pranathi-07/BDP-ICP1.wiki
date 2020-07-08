# ICP8

## 1.Spark Programming: Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 

* Import Spark package and set system property to winutils 

* Set the spark configuration and initialize spark context.

* Read the input file using spark context 

* Using flatmap split the input into word and count  

* Map the words and add the count using reducebykey() method

* save the output to a file

* Count the number of times 'are' keyword has occurred by using filter() and displaying its count.

* print the top 2 words from the file.

**code**

![](https://user-images.githubusercontent.com/60241219/86971067-24eb0c00-c136-11ea-9ff4-84f82b55bc20.PNG)

**output:**

![](https://user-images.githubusercontent.com/60241219/86971069-24eb0c00-c136-11ea-977a-c129f328442f.PNG)

**Present your use case in map reduce paradigm as shown below (for word count).**

![](https://user-images.githubusercontent.com/60241219/86973121-ae500d80-c139-11ea-9d43-a95b977271c0.jpeg)

## 2.Secondary Sorting in Map ReduceSecondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it. 

* First split the input dataset with ',' and frame it as a required format using map function.

* Now using groupByKey and map values with the temperature and convert it into array then sort it as shown in the code line #25.

* Used hash HashPartitioner and made 2 partitions

**code:**

![](https://user-images.githubusercontent.com/60241219/86971063-24527580-c136-11ea-8bc7-8a530fcff0df.PNG)

**output:**

![](https://user-images.githubusercontent.com/60241219/86971066-24527580-c136-11ea-8f69-9beb28346f81.PNG)
