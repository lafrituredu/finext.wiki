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


**Crear database:**

php artisan migrate:fresh

php artisan db:seed --class=CategorySeeder

## **Frontend**

For the frontend the framework used is React + Vite

**Frontend structure:**

└───Frontend

    └───src

        ├───api                 \<- Services used to fetch data from the API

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

# DEPLOY MANUAL