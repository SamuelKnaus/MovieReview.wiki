# Database design and implementation

## Database design

The database of the Movie Review API will contain tables to store **reviews**,  **movies**, and **categories**. Because we implement an identity provider as our third component, the **users** will be stored in a different database that is only accessed by the third component itself. Requests and tokens to the identity provider will be used to handle authentication.

![Movie Review Class Diagram](https://github.com/SamuelKnaus/MovieReview/blob/master/uploads/wiki/ClassDiagramExteded.jpg)

*Figure 1: Movie Review API: Class Diagramm (Extended)*

### Movie
The movie table contains all the movies that users can write a review for.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|-|Unique identifier for each movie|unique, auto-increment|primaryKey|
|title|string|-|Title of the movie|nullable=False|-| 
|director|string|-|Name of the movie's director|nullable=False|-| 
|length|int|must be > 0|Length of the movie in seconds|nullable=False|-| 
|release_date|date|-|Release date of the movie|nullable=False|-| 
|category_id|int|-|Reference to the movie's category|nullable=False, ondelete=RESTRICT|foreignKey(Category.id)| 

### Category
This table contains all the categories which describe the different genres of movies.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|-|Unique identifier for each movie|unique, auto-increment|primaryKey|
|title|string|-|Title of the category|nullable=False|-| 

### Review
Stores the reviews that users wrote for certain movies.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|int|-|Unique identifier for each movie|unique, auto-increment|primaryKey|
|rating|int|1..5|Rating from 1 to 5 stars|nullable=False|-| 
|comment|text|-|Actual text of the review|nullable=False|-| 
|date|datetime|-|Release date and time of the review|nullable=False|-| 
|author|string|-|Username of the review author|nullable=True|-| 
|movie_id|int|-|Reference to the movie that this review belongs to|nullable=False, ondelete=CASCADE|foreignKey(Movie.ID)| 

### User
This table stores the user information and the role of the users.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|username|string|-|Unique username for identification|unique, nullable=False|primaryKey| 
|email_address|string|Follows the format `a@b.c`|User's email address|unique, nullable=False|-| 
|password|string|-|Hashed user password|nullable=False|-| 
|role|enum|Value is in {'ADMIN', 'BASIC_USER'}|Role of the user - Admins have privileges|nullable=False|-| 



## Database implementation

[https://github.com/SamuelKnaus/MovieReview/tree/master/backend/database](https://github.com/SamuelKnaus/MovieReview/tree/master/backend/database)


## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design & implementation + handing in|Jonah Siedler|4| 
|Database design & implementation + handing in|Samuel Knaus|5| 
|Readme|Jawad Akhtar|2,5| 
|Readme|Marius Diamant|2,5| 