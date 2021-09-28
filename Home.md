# Welcome to the SWO Web wiki!

Here I will explain how the web works. 

This project consist in a web for the recruitment team and the interviewers from SoftwareONE, that allows them to, save applicants data and questions (and their categories and subcategories) to ask to the applicants.


# Parts 
This project works in **four** parts:

* Frontend, that is a SPA that works with VUE3
* REST, the calls from the Frontend works with axios and they are recived and managed in the Backend with express
* Backend, that controls the REST calls from the Frontend and access to the local database.(In this repository you will only find the Frontend part, for the Backend, visit [this page](https://github.com/MarcosMC17/SWOWebBack).)
* Database, that works with SQLite3. For this project I used a [synchroniced SQLite package](https://www.npmjs.com/package/sqlite-sync).


# Requirements
The web must allow you to,
* View a list
* Create a new
* Edit
* Remove from the database

for each of this categories:

* Applicants
* Questions
* Categories
* Subcategories



# Faults
At the moment, the only parts of the CRUD that work are (regardless of the fact that CORS gives a problem):

* Categories
> CREATE, READ, UPDATE
* Subcategories
> CREATE
* Questions
> CREATE, READ
* Applicants
> CREATE, READ, UPDATE

DELETE doesn't works on any of the objects yet.

Sometimes, the database data isn't charged on the frontend list (when the server is started or when the table rows are updated), so you have to click on other page of the web and return to the page you want to see. Or just reload.

# Database
The database has 4 tables:

* Applicants: 
> "AppID"	INTEGER\
> "IntDate"	Date\
> "AppName"	varchar(255)\
> "AppPosition"	varchar(255)\
> "IntName"	varchar(255)\
> "IntPosition"	varchar(255)\
> "CodingScore"	int\
> "stack"	varchar(255)\
> PRIMARY KEY("AppID" AUTOINCREMENT)

* Questions: 
> "QId"	INTEGER\
> "Question"	varchar(255)\
> "IdCat"	varchar(255)\
> "IdSubcat"	varchar(255)\
> "SampleAnswer"	varchar(255)\
> PRIMARY KEY("QId" AUTOINCREMENT)

* Categories:
> "IdCat"	INTEGER\
> "CatName"	varchar(255)\
> PRIMARY KEY("IdCat" AUTOINCREMENT)

* Subcategories:
> "IdSubcat"	INTEGER\
> "SubcatName"	varchar(255)\
> PRIMARY KEY("IdSubcat" AUTOINCREMENT)


# Notes

* The code is slightly commented for a better understanding
