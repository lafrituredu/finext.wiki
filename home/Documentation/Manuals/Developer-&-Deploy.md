---
title: Developer & Deploy
---
# Developer manual

## **Packages version:**

node: v25.8.2

npm: 11.12.1

mysql (server): 10.11.14-MariaDB-0ubuntu0.24.04.1

PHP: 8.3.6

## **Backend**

For the backend the framework used is **Laravel**, the name of the dir is “Backend”, as we used Laravel we used the MVC system for our application, and these are the models and Controllers:

**Backend structure:**

<table>
<tr>
<td>

├───Backend

│   ├───app

│   │   ├───Http

│   │   │   ├───Controllers

│   │   │   └───Middleware

│   │   ├───Models

│   │   ├───Providers

│   │   └───Services

│   ├───bootstrap

│   │   └───cache

│   ├───config

│   ├───database

│   │   ├───factories

│   │   ├───migrations

│   │   └───seeders

│   ├───public

│   ├───resources

│   │   ├───css

│   │   ├───js

│   │   └───views

│   ├───routes
</td>
</tr>
</table>


**Models:**

**Controllers:**

**.env (despliegue):**

<table>
<tr>
<td>

APP_NAME=Laravel

APP_ENV=local

APP_KEY=base64:SIepdkxEU+exQhXmeSDOyiC9us0PEXF5QmawRzBi1GM=

APP_DEBUG=true

APP_URL=https://finext.cat

FRONTEND_URL=https://finext.cat

DB_CONNECTION=mysql

DB_HOST=127.0.0.1

DB_PORT=3306

DB_DATABASE=finext

DB_USERNAME=ThxIng3r

DB_PASSWORD=76tuYGKjdsal

MAILTRAP_API_TOKEN=af7f44fbf58e6563c8e7e9ede100a694

MAILTRAP_API_ENDPOINT=https://send.api.mailtrap.io/api/send

GOOGLE_CLIENT_ID=538855931751-8b7juhgkoitp6280au3s81bq53vsvbhf.apps.googleusercontent.com

GOOGLE_CLIENT_SECRET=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

GOOGLE_REDIRECT_URI=https://finext.cat/api/auth/google/callback

GOOGLE_FRONTEND_REDIRECT_URI=https://finext.cat/auth/google/callback
</td>
</tr>
</table>


**Create database:**

php artisan migrate:fresh

php artisan db:seed --class=CategorySeeder

For running the backend in dev we have to use the command: php artisan serve

**Routes**

For the routes we only need one redirect in web.php

Route::get('/{any}', function(){

    _return_ file_get_contents(public_path('index.html'));

})-\>where('any','.\*');

And the api.php:

__

All the models look quite similar, lets see an example:

We code the fillable data for our cruds and then we load the relations in the database.

The user only needs to see its information so we use a lot of the user relationship so we give to the user only his Categories,Transactions,etc…

As seen in the code we always ask for the user that makes the request and if the user's id is not the same as the Category user id then we dont let them proceed. All the other controllers have the same validation on each function.

## 

## **Frontend**

For the frontend the framework used is React + Vite

For working on the project, we decided to create a directory dedicated to the API and services (all requests to the API). We also created a components directory to modularize the project. Additionally, we created a language directory for translating the entire website, and a contexts directory, where the web application calls the API and stores data in contexts (so there are no unnecessary or redundant fetches). We also have a pages directory where we store the main pages, and finally a utils directory, where we place reusable components and functions used throughout the project.

**Frontend structure:**

└───Frontend

    └───src

        ├───api                			 \<- Services used to fetch data from the API

        ├───assets

        │   └───icons				\<- Web icons

        ├───components			\<- Reusable components used across pages

        │   ├───bills

        │   ├───buttons

        │   ├───layout

        │   ├───materials

        │   ├───profile

        │   ├───register

        │   └───transactions

        ├───contexts				\<- Context data (for no useless refetch)

        ├───language				\<- Folder containing language JSON files

        │   ├───en

        │   └───es

        ├───pages				\<- Frontend pages

        └───utils				\<- Utility functions

**Api**

For all the request to the api we have created an api instance with axios for use in all the services

**Services**

The ItemServices for example CategoryService were created for modularity in the api requests, all of them are about an Entity or item, so we have to make an interface or type for the item and create the functions to get the data from the api.

**Context**

The contexts are used for removing unnecessary fetches, we create a useState constant that we’ll import wherever we need them.

**Page**

Here is where the user sees the content displayed, for using the item we have to import the context and use it, for obtaining the context of Categories we use useCategories and now we can use them in the page.

# DEPLOY MANUAL

For deploying the server we need to make a build of the frontend and make a zip of the build (it hase to be named dist.zip):

Then we have to make a zip of the Backend:

Once the two zips are done we have to upload them to the server

Once in the server we have to execute the command **sudo cp -r Backend /var/www/Finext**

Then, at the deployment user home, we created a deploy.sh script to speed up the process, and the deployment will be completed.