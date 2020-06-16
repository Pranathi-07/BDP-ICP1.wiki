###  Implementing Matrix multiplication using map reduce

We take two input matrices M and N with informat (M,i,j,Mij) and (N,j,k,Njk)


![](https://user-images.githubusercontent.com/60241219/84721933-7b09cc80-af47-11ea-863f-7c76818018a8.PNG)

![](https://user-images.githubusercontent.com/60241219/84721929-77764580-af47-11ea-82c1-ebde59ee4019.PNG)


# Mapper class:

Map function generates key value pairs for each (i,k) with values (M,i,j,Mij) and (N,j,k,Njk) for all values of j.

![](https://user-images.githubusercontent.com/60241219/84721949-84933480-af47-11ea-935c-dcc6b610bfa1.PNG)


# Reducer class:

Reduce function takes each (i,k) pair, sorts the values starting with Q in matrix 1 and sorts values starting with R in matrix 2. It then multiplies Mij_ with Njk and finally calculates their sum.

![](https://user-images.githubusercontent.com/60241219/84721956-8957e880-af47-11ea-8eb1-7a4df04963a3.PNG)


# main class:

It is responsible for config settings, control flow and execution of map and reducer classes.


![](https://user-images.githubusercontent.com/60241219/84721944-81984400-af47-11ea-8b98-af78b1453c45.PNG)

Output: Run the main class for output generation

![](https://user-images.githubusercontent.com/60241219/84721961-8bba4280-af47-11ea-8c9d-8f4dcdc87eba.PNG)


References:

https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/ 