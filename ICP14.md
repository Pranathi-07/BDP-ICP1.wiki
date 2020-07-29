# ICP14

## 1.Classification: 

### Algorithms

**a.Naïve Bayes**

**b.Decision Tree**

**c.Random Forest**

* Intializing the spark session and take read the csv file into a dataframe

* Print the scheme and change the some columns to integer type and check for the schema

* Instantiate the vector assembler and transform the data using the variable

* Split the data into train and test data

* Create a classifier for the navieBayes, fit transform the data and predict the values

* Use the multiclassClassification to get the accuracy

![](https://user-images.githubusercontent.com/60241219/88753849-f227a880-d122-11ea-9093-1660ece2a977.PNG)

* Implement the naviesBayes model and get the accuracy

* create a classifier for the DecisionTree and train the model using the classifier

* Predict the the data using the model and get the accuracy using the multiclassClassification

![](https://user-images.githubusercontent.com/60241219/88753852-f2c03f00-d122-11ea-897f-80ba1d90fe85.PNG)

* Create a classifier for the RandomForest 

* Fit and transform the data, predict the data 

* Get the accuracy score

![](https://user-images.githubusercontent.com/60241219/88753853-f2c03f00-d122-11ea-85c4-7852922a2fec.PNG)

### Outputs

![](https://user-images.githubusercontent.com/60241219/88753856-f2c03f00-d122-11ea-812b-c875ee8b0783.PNG)

![](https://user-images.githubusercontent.com/60241219/88753857-f358d580-d122-11ea-99a9-323802b50003.PNG)

![](https://user-images.githubusercontent.com/60241219/88753846-f0f67b80-d122-11ea-8cdb-dc2cb97985af.PNG)

![](https://user-images.githubusercontent.com/60241219/88753847-f18f1200-d122-11ea-95c5-aaf21de7e07e.PNG)

## 2.Clustering: Kmeans 

* Initialize the spark session 

* Load the data from the csv file into a dataframe

* select some columns into a dataframe diabetes_df and use the vectorassembler to transform the data

* Instantiate the Kmeans classifier and train the model using the dataframe

* Make predictions and show the result like centers, show the result of the predicted data

![](https://user-images.githubusercontent.com/60241219/88753880-fe136a80-d122-11ea-85ab-d612575701d3.PNG)

### Outputs

![](https://user-images.githubusercontent.com/60241219/88753878-fe136a80-d122-11ea-89b7-e37b68d794d4.PNG)

## 3.Regression:

### Algorithm

**a.Linear Regression**

**b.Logistic Regression**

* Initialize the spark session 

* Load the data from the csv file into a dataframe

* Instantiate the vector assembler and transform the data using the variable

Instantiate the linearregression and train the model with the data

Get the coefficient and Intercept values

Using the model summary get the total iterations, objective History, RMSE and r2 scores.

Create a sub dataframe and apply logistic regression on the data 

Using the model get the coefficient, Intercept values, Multinomial coefficients and multinomial Intercept values

![](https://user-images.githubusercontent.com/60241219/88753891-053a7880-d123-11ea-8b71-ed88dfe16955.PNG)

### Outputs

![](https://user-images.githubusercontent.com/60241219/88753889-053a7880-d123-11ea-96dd-9a39fa461c40.PNG)

![](https://user-images.githubusercontent.com/60241219/88753890-053a7880-d123-11ea-875b-6794c6c3d64d.PNG)


