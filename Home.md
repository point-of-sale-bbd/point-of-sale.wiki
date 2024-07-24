# Welcome to the point-of-sale wiki!

# User stories

* As a user, I want to add a new product to be listed on the app.
* As a user, I want to be able to delete a product so that it is no longer listed on the app.
* As a user, I want to be able to request the whole inventory so that I can see all products and their details.
* As a user, I want to be able to add to the quantity of an available product.
* As a user, I want to be able to make a purchase that adds to profits and reduces the inventory.
* As a user, I want to be able to update the details of an existing product, such as its name, price, and description, so that the information remains accurate and current.
* As a user, I want to be able to search for products by name or category so that I can quickly find what I am looking for.
* As a user, I want to manage multiple categories for products so that I can organize my inventory efficiently.
* As a user, I want to have a secure login system so that only authorized personnel can access and manage the inventory.

## nice-to-haves

* As a user, I want to be able to apply discounts or promotions to specific products so that I can offer special deals to customers.
# Data Modelling

## product

* collection: **product**

```json
{
"id":"auto-gen-string",
"name": "string",
"description": "string",
"price": "number",
"quantity":"int",
"category": ["toiletries", "hardware"],
}
```

## Category

* collection: **categories**

```json
{
"id":"auto-gen-string",
"name": "string",
"description": "string",
}
```

## Users

* collection: **users**









