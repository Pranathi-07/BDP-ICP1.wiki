# ICP9

## K-Means Clustering Algorithm

* Initially we generated the Random Data using the Dense Vectors provided by the Breeze which is a numerical library of Spark.

* From the data generated, we choosen the initial centers for all the clusters.

* Get the closest points and map them and reduce them.

* Using the reduced points map new points and calculate the Distance.

* Them get Final new centers for the data.

**CODE AND OUTPUT**

![](https://user-images.githubusercontent.com/60241219/87115315-7b407380-c238-11ea-9c31-b84d17d01c48.PNG)

![](https://user-images.githubusercontent.com/60241219/87115316-7b407380-c238-11ea-927b-c30ba127223f.PNG)

## Merge Sort Algorithm

* Initialize the spark context

* For merge sort we need to divide the array into sub-arrays to sort the elements.

* We divide the array to sub-array till there is single element

* then sort the sub-array and then merge them together

* First sort the first half and then the second half

* Merge is done by creating temp arrays and copy the data into them

**CODE AND OUTPUT**

![](https://user-images.githubusercontent.com/60241219/87115317-7b407380-c238-11ea-9437-5c3606a705e5.PNG)

![](https://user-images.githubusercontent.com/60241219/87115318-7b407380-c238-11ea-9c24-799670e5280a.PNG)

![](https://user-images.githubusercontent.com/60241219/87115319-7bd90a00-c238-11ea-97bb-e317e233d24b.PNG)

![](https://user-images.githubusercontent.com/60241219/87115320-7bd90a00-c238-11ea-93ae-acdd1764ba91.PNG)

## DepthFirst Search 

* Initialize the spark context

* Initialize the graph with all the nodes and their neighbors

* Defining the DFS function with start vertex and graph as parameters

* Check if the vertex is visited,if visited then ignore

* Else add the node to visited and then check for its neighboring nodes to run through the function

* Backtrack to the least depth possible if struck.

**CODE AND OUTPUT:**

![](https://user-images.githubusercontent.com/60241219/87115321-7bd90a00-c238-11ea-82e1-df363801f94f.PNG)

![](https://user-images.githubusercontent.com/60241219/87115314-7aa7dd00-c238-11ea-9d46-ecf63dd4769a.PNG)









