# Phase-4-Code-Challenge
This project implements a backend API for managing Pizza Restaurants using Flask and SQLAlchemy, with a provided React frontend for testing.

The focus is on building out the Flask API, including models, validations, and routes.

Setup
Backend
pipenv install
pipenv shell


Run the server:

python server/app.py


The API will be available at http://localhost:5555

Frontend

Install dependencies:

npm install --prefix client


Run the React app:

npm start --prefix client


The frontend will be available at http://localhost:4000

Database Setup

Set the Flask app:

export FLASK_APP=server/app.py


Initialize and migrate:

flask db init
flask db migrate -m "initial migration"
flask db upgrade head


Seed the database:

python server/seed.py

Models & Relationships

Restaurant

has many Pizzas through RestaurantPizzas

Pizza

has many Restaurants through RestaurantPizzas

RestaurantPizza

belongs to one Restaurant and one Pizza

validates price (must be between 1 and 30)

cascades delete when a Restaurant is deleted

API Endpoints
GET /restaurants

Returns all restaurants:

[
  { "id": 1, "name": "Karen's Pizza Shack", "address": "address1" },
  { "id": 2, "name": "Sanjay's Pizza", "address": "address2" },
  { "id": 3, "name": "Kiki's Pizza", "address": "address3" }
]

GET /restaurants/:id

Returns a restaurant with its pizzas:

{
  "id": 1,
  "name": "Karen's Pizza Shack",
  "address": "address1",
  "restaurant_pizzas": [
    {
      "id": 1,
      "pizza_id": 1,
      "restaurant_id": 1,
      "price": 1,
      "pizza": {
        "id": 1,
        "name": "Emma",
        "ingredients": "Dough, Tomato Sauce, Cheese"
      }
    }
  ]
}


If not found:

{ "error": "Restaurant not found" }

DELETE /restaurants/:id

Deletes a restaurant and its associated RestaurantPizzas.

Success: returns 204 No Content

If not found:

{ "error": "Restaurant not found" }

GET /pizzas

Returns all pizzas:

[
  { "id": 1, "name": "Emma", "ingredients": "Dough, Tomato Sauce, Cheese" },
  { "id": 2, "name": "Geri", "ingredients": "Dough, Tomato Sauce, Cheese, Pepperoni" },
  { "id": 3, "name": "Melanie", "ingredients": "Dough, Sauce, Ricotta, Red peppers, Mustard" }
]

POST /restaurant_pizzas

Creates a new RestaurantPizza (associating a Pizza with a Restaurant).

Request body:

{ "price": 5, "pizza_id": 1, "restaurant_id": 3 }


Success response:

{
  "id": 4,
  "price": 5,
  "pizza_id": 1,
  "restaurant_id": 3,
  "pizza": {
    "id": 1,
    "name": "Emma",
    "ingredients": "Dough, Tomato Sauce, Cheese"
  },
  "restaurant": {
    "id": 3,
    "name": "Kiki's Pizza",
    "address": "address3"
  }
}


Validation errors:

{ "errors": ["Price must be between 1 and 30"] }

Testing Options

You can test your API by:

Running pytest:

pytest -x


Importing the provided Postman collection (challenge-1-pizzas.postman_collection.json)

Using the React frontend at http://localhost:4000
