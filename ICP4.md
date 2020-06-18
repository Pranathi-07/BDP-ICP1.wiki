# task1:
## Creation of Table in Hive and Loading of data

create table petrol(distributer_id STRING, distributer_name STRING, amt_IN STRING, amy_OUT STRING, vol_IN INT, vol_OUT INT, year INT) row format delimited fields terminated by ‘,’ stored as textfile;

load data local inpath '/home/cloudera/Desktop/petrol.txt' into table petrol

![](https://user-images.githubusercontent.com/60241219/85076111-2eabd000-b185-11ea-8ab5-1f1c031150f3.PNG)

1. In real life what is the total amount  of petrol in volume  sold by every distributo

SELECT distributer_name,SUM(vol_OUT)  FROM  petrol GROUP  BY distributer_name;

![](https://user-images.githubusercontent.com/60241219/85076026-1045d480-b185-11ea-95f2-26e4c9551ce7.PNG)

2. Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually

SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT desc limit 10;

![](https://user-images.githubusercontent.com/60241219/85076032-1340c500-b185-11ea-878f-e46eb6719833.PNG)

3. Find real life 10 distributor name who sold petrol in the least amount

SELECT distributer_id,vol_OUT FROM petrol order by vol_OUT limit 10;

![](https://user-images.githubusercontent.com/60241219/85076041-163bb580-b185-11ea-9e37-6dc7f21bc54c.PNG)

4. clusterby

SELECT distributer_id,vol_OUT FROM petrol cluster by distributer_id;

![](https://user-images.githubusercontent.com/60241219/85076065-1cca2d00-b185-11ea-9826-d63e46342e4c.PNG)

5. distributed by and sort by

SELECT distributer_id,vol_OUT FROM petrol distribute by distributer_id sort by vol_OUT;

![](https://user-images.githubusercontent.com/60241219/85076074-1f2c8700-b185-11ea-9d68-48ff0e220164.PNG)

6. List all distributors who have this difference, along with the year and the difference which they have in that year

select distributer_id,year,(vol_IN-vol_OUT) as difference from petrol where (vol_IN-vol_OUT)>500;

![](https://user-images.githubusercontent.com/60241219/85076057-19cf3c80-b185-11ea-862e-5662b21e03a8.PNG)

# Task 2

## Creation of Table in Hive and Loading of data

create table olympicnew(athelete STRING, age INT, country STRING, year STRING, closing STRING, sport STRING, gold INT, silver INT, bronze INT, total INT) row format delimited fields terminated by "\t" stored as textfile;

load data local inpath '/home/cloudera/Desktop/olympic_data.csv' into table olympicnew;

![](https://user-images.githubusercontent.com/60241219/85076234-59962400-b185-11ea-9503-1f2a557d0ad4.PNG)

1. Total number of medals won by each country in swimming.

select country,SUM(total) from olympicwhere sport = 'Swimming' GROUP BY country;

![](https://user-images.githubusercontent.com/60241219/85076163-3ff4dc80-b185-11ea-914f-8cc8bd8ac96b.PNG)

2. Display real life number of medals India won year wise.

select year,SUM(total) from olympicnew where country = 'India' GROUP BY year;

![](https://user-images.githubusercontent.com/60241219/85076185-47b48100-b185-11ea-8aa1-6c8eb3bef7fa.PNG)

3. Find the total number of medals each country won display the name along with total medals.

select country,SUM(total) from olympicnew GROUP BY country;

![](https://user-images.githubusercontent.com/60241219/85076193-4a16db00-b185-11ea-9896-6df17dd34b34.PNG)

4. Find the real life number of gold medals each country won.

select country,SUM(gold) from olympicnew GROUP BY country;

![](https://user-images.githubusercontent.com/60241219/85076216-5307ac80-b185-11ea-9869-cc00a7e5af33.PNG)

5. Which country got medals for Shooting, year wise classification

select country,year from olympicnew where sport = 'Shooting' group by country,year order by year;

![](https://user-images.githubusercontent.com/60241219/85076221-54d17000-b185-11ea-897e-e88a4d10724a.PNG)

# task:3

1. Create 3 tables called movies, ratings and users. Load the data into tables.

create table ratings(userID INT, movieid INT, rating INT, timestamp STRING) row format delimited fields terminated by ',' stored as textfile;

load data local inpath '/home/cloudera/Desktop/ratings.csv' into table ratings;

create table movies(movieid INT, title STRING, genres STRING) row format delimited fields terminated by ',' stored as textfile;

load data local inpath '/home/cloudera/Desktop/movies.csv' into table movies;

![](https://user-images.githubusercontent.com/60241219/85076256-631f8c00-b185-11ea-82f5-37ffb7453aba.PNG)
![](https://user-images.githubusercontent.com/60241219/85076257-63b82280-b185-11ea-93e5-f498f7fb7e5f.PNG)

2. list all the movies with genres actiona nd drama

select * from movies where genres like '%Drama%' and genres like '%Action%';

![](https://user-images.githubusercontent.com/60241219/85076259-63b82280-b185-11ea-8374-1e4bcdb335f7.PNG)

3. List movie ids of all movies with rating equal to 5

select movieid,rating from ratings where rating=5;

![](https://user-images.githubusercontent.com/60241219/85076260-63b82280-b185-11ea-948e-e31b1303d071.PNG)

4. Find top 11 average rated "Action" movies with descending order of rating.

select m.title,avg(r.rating) as x from movies m join ratings r on (m.movieid=r.movieid) where m.genres like '%Action%' group by m.title order by x desc limit 11;

![](https://user-images.githubusercontent.com/60241219/85076254-631f8c00-b185-11ea-977e-c454552231c2.PNG)


