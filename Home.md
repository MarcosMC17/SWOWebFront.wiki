# Welcome to the SWOWebFront wiki!

Here I will explain how the web works. 

This project works in **four** parts:

* Frontend, that is a SPA that works with VUE3
* REST, the calls from the Frontend works with axios and they are recived and managed in the Backend with express
* Backend, that controls the REST calls from the Frontend.
* Database, that works with SQLite3. For this project I used a [synchroniced SQLite package](https://www.npmjs.com/package/sqlite-sync).

In the moment, the only parts of the CRUD that work are (regardless of the fact that CORS gives a problem):

* Categories
> CREATE, READ, UPDATE
* Subcategories
> CREATE
* Questions
> CREATE, READ
* Applicants
> CREATE, READ, UPDATE



