# TeamID: 2

# Ravindhar Reddy chennapareddy -10 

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
 
## Main class :
 
Executing the jar file in Hadoop:
 

## Output:

We get the output as categories  and uploads count as the key values 
 

We filter the data using the head and sort commands in hdfs

 

## Objective:

_ProblemStatement2:_

Find the top 10 rated videos on YouTube.

## Map class:

In mapper class we get the data and separate the video id and rating .

The key is the video id and value is rating for the respective.
 
## Reduce class:

In Reduce phase get the number of ratings and rating value 

Calculate the rating for each video which is output for the reducer.
 
## Main class:
 
## Output:

We get the key values as video id and rating as below:

 
We filter the data using sort and head commands
 


Objective:
HIVE USECASE
Create a hive table using complex data types like array:

create table Zomato(Restaurant_ID INT, Restaurant_Name STRING, Country_Code SMALLINT, City STRING, Address ARRAY<STRING>, Locality ARRAY<STRING>, Locality_Verbose ARRAY<STRING>, Longitude FLOAT, Latitude FLOAT, Cuisines ARRAY<STRING>, AverageCost_2 INT, Currency STRING,Has_Tablebooking STRING,Has_Onlinedelivery STRING, Isdelivering_now STRING, Switchtoorder_menu STRING, Price_range TINYINT, Aggregate_rating FLOAT, Rating_color STRING, Rating_text STRING, Votes INT)row format delimited fields terminated by ‘,’ collection items terminated by '#' stored as textfile tblproperties ("skip.header.line.count"="1");

Dataload from CSV file to hive table:

load data local inpath '/home/cloudera/Desktop/zomato.csv' into table Zomato;

check if the data has been loaded properly: select * from Zomato;

 

query1:Restaurants which currency mathes with india

select Restaurant_ID,Restaurant_Name,Currency from Zomato where Currency like 'Indian%'

 
query2: using count to get numbers of restaurants in each countrycode.

select Country_Code, count(Country_Code) from Zomato group by Country_Code;

 

query3: To get top 10 restaurants with online delivery and highest rating

select Restaurant_ID,Restaurant_Name,Aggregate_rating from Zomato where Has_Onlinedelivery="Yes" order by Aggregate_rating desc limit 10;

 

query4:Concatinate latitude and longitude for country code 166

select Restaurant_Name,concat(Latitude,",",Longitude) as location from Zomato where Country_Code=166 limit 10;
 

query5: resturants which offer more than 6 cuisines

select  Restaurant_Name, size(Cuisines) as number of cuisines from Zomato where size(Cuisines)>6;

 

query6:condition on cuisines array with american and italian

select Restaurant_Name,AverageCost_2 from Zomato where array_contains(Cuisines,"American","Italian") limit 10;

 

query7:average rating for each country

select Country_Code,avg(Aggregate_rating) as Avg_country_rating from Zomato Cluster by Country_Code;

 

query8:wordcount for rating text

select word,count(1) as cnt from (select explode(Rating_text) as word from Zomato) group by word order by cnt;

 

 

query9:top 2 restaurants with highest votes for each Excellent and very good rating text 

select Restaurant_ID,City from (select Restaurant_ID,City, votes from Zomato where Rating_text="Excellent" order by votes desc limit 2 UNION ALL select Restaurant_ID,City, votes from Zomato where Rating_text="Excellent" order by votes desc limit 2) as D;

 

 

query10:Display all cities for country code 1

select City from Zomato where Country_Code=1 sort by City;

 

 

Objective:

SOLR USECASE

creating the schema and collection for zomato dataset.

solrctl instancedir --generate /tmp/zomato_1

gedit /tmp/zomato_1/conf/schema.xml

solrctl instancedir --create zomato_1 /tmp/zomato_1

solrctl collection --create zomato_1

 

Add the required fields in the schema.xml file

 


Copy the csv file and paste it to the solr collection created to load the data.

 

query1:Display all the restaurants name with Japanese cuisine

 

query2: Display Restaurant name ,city and rating of the restaurants with indian currency and average cost is between 300 to 700

 

query3:Display Restaurant name ,city,currency and votes of the restaurants whose votes are more than 5000

 

quer4:Restaurants which have rating text as Very Good

 

query5: restaurants which have rating greater than 4 and votes more than 5000

 

query6: restaurants which are currently delivering online

 

query7:facet on the country codes

 

 

query8:restaurants with rating more than 4.5 in Banglore and Hyderabad

 

query9:Latitude and longitudes of the restaurants with seafood cuisine in india

 

query10:resturants which are rated poor or not rated are displayed

 

References:
1.	http://stevekrenzel.com/finding-friends-with-mapreduce
2.	https://acadgild.com/blog/hive-complex-data-types-with-examples
3.	https://lucidworks.com/2009/03/31/nested-queries-in-solr/

