# Database design and implementation

## Database design

When designing the database we extended and refined the class diagram from [DL1. RESTful API description](https://github.com/SamuelKnaus/MovieReview/wiki/RESTful-API-description) to visualize the database schema for our Movie Review API. 

![Movie Review Class Diagram](https://github.com/SamuelKnaus/MovieReview/blob/master/uploads/wiki/ClassDiagramExteded.jpg)

*Figure 1: Movie Review API: Class Diagramm (Extended)*

### Movie
The movie table contains all the movies that users can write a review for. It can be used together with the table _Review_ to match reviews with movies.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|ID|int|-|Unique identifier for each movie|unique, auto-increment|primaryKey|
|Title|string|-|Title of the movie|nullable=False|-| 
|Director|string|-|Name of the movie's director|nullable=False|-| 
|Length|int|must be > 0|Length of the movie in seconds|nullable=False|-| 
|ReleaseDate|date|-|Release date of the movie|nullable=False|-| 
|CategoryID|int|-|Reference to the movie's category|nullable=False, ondelete=RESTRICT|foreignKey(Category.ID)| 

### Category
This table contains all the categories which describe the different genres of movies.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|ID|int|-|Unique identifier for each movie|unique, auto-increment|primaryKey|
|Title|string|-|Title of the category|nullable=False|-| 

### Review
Stores the reviews that users wrote for certain movies.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|ID|int|-|Unique identifier for each movie|unique, auto-increment|primaryKey|
|Rating|int|1..5|Rating from 1 to 5 stars|nullable=False|-| 
|Comment|text|-|Actual text of the review|nullable=False|-| 
|Datetime|datetime|-|Release date and time of the review|nullable=False|-| 
|AuthorID|int|-|Reference to the review's author|nullable=True, ondelete=SET NULL|foreignKey(User.ID)| 
|MovieID|int|-|Reference to the movie that this review belongs to|nullable=False, ondelete=CASCADE|foreignKey(Movie.ID)| 

### User
This table stores the user credentials and also the roles of the users.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|ID|int|-|Unique identifier for each movie|unique, auto-increment|primaryKey|
|Username|string|-|Unique username for identification|unique, nullable=False|-| 
|EmailAddress|string|Follows the format `a@b.c`|User's email address|unique, nullable=False|-| 
|Password|string|-|Hashed user password|nullable=False|-| 
|Role|enum|Value is in {'Admin', 'BasicUser'}|Role of the user - Admins have privileges|nullable=False|-| 



## Database implementation

[https://github.com/SamuelKnaus/MovieReview/tree/master/backend/database](https://github.com/SamuelKnaus/MovieReview/tree/master/backend/database)


## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design & implementation + handing in|Jonah Siedler|4| 
|Database design & implementation + handing in|Samuel Knaus|5| 
|Readme|Jawad Akthar|2,5| 
|Readme|Marius Diamant|2,5| 