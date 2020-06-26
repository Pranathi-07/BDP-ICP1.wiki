# 1.Film Dataset

_Creating Schema Config:_ solrctl instancedir --generate  /tmp/movies_latest

_Editing Schema Config :_ gedit /tmp/movies_latest/conf/schema.xml

![](https://user-images.githubusercontent.com/60241219/85811744-879adb80-b724-11ea-8b9b-4170aec87b81.png)

_Instancedirand collection:_

solrctl instancedir --create movies_latest /tmp/movies_latest

solrctl collection --create movies_latest

![](https://user-images.githubusercontent.com/60241219/85811736-8669ae80-b724-11ea-827a-8b47b4a4b2c2.png)

_upload the dataset_

![](https://user-images.githubusercontent.com/60241219/85811738-8669ae80-b724-11ea-83eb-f9f9f740b33e.png)

**Keyword matching**

1. name:Blue

![](https://user-images.githubusercontent.com/60241219/85811746-88337200-b724-11ea-8db1-e573e44a2bbd.png)

**Wildcard matching**

2.name : ?lue

![](https://user-images.githubusercontent.com/60241219/85811745-879adb80-b724-11ea-908a-e01474f641ed.png)

**Proximity matching**

3.name : "Big House"~2

![](https://user-images.githubusercontent.com/60241219/85811740-879adb80-b724-11ea-88fd-2c81145dcb1e.png)

**Range searches**

4.initial_release_date: [2002-01-01 TO 2004-01-01]

![](https://user-images.githubusercontent.com/60241219/85811742-879adb80-b724-11ea-9a2a-29f9fcec4e7e.png)

**Fuzzy logic**

5.name:PARK~

![](https://user-images.githubusercontent.com/60241219/85811739-87024500-b724-11ea-8b65-f1b7ee24cf9c.png)

# 2.Books Dataset

_Creating Schema Config:_ solrctl instancedir --generate /tmp/Books

_Editing Schema Config :_ gedit /tmp/Books/conf/schema.xml

_Instancedirand collection:_

solrctl instancedir --create Books /tmp/Books

solrctl collection --create Books

![](https://user-images.githubusercontent.com/60241219/85811733-85d11800-b724-11ea-9c3b-8080b9190fb2.png)


_1. To get all the Books which are In stock_

inStock: true

![](https://user-images.githubusercontent.com/60241219/85811725-849feb00-b724-11ea-9141-b974f3bf4ddc.png)


_2.TO get the cat,price and author of the books under scfi genre_

_In q field_
  
genre_s:scifi

_In fl field_

cat,price_c,author_s

![](https://user-images.githubusercontent.com/60241219/85811727-85388180-b724-11ea-8a9f-10be360ab687.png)

_3.facet_

_In q field_

sequence_i:2

_facet field_ : inStock 

![](https://user-images.githubusercontent.com/60241219/85811728-85388180-b724-11ea-8bce-e9f3d6d3db1c.png)

![](https://user-images.githubusercontent.com/60241219/85811729-85388180-b724-11ea-9f91-0c7292817e10.png)

4.Price range

_In q field_

price : [5 TO 7]

![](https://user-images.githubusercontent.com/60241219/85811730-85388180-b724-11ea-8ecd-8111168d5f34.png)

5.Author Word match

_In q field_

author:"George"

![](https://user-images.githubusercontent.com/60241219/85811732-85d11800-b724-11ea-829f-81aa21e3b4e5.png)