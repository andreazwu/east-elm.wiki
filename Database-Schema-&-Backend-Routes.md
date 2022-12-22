![dbdiagram](https://user-images.githubusercontent.com/17817050/208199935-9916de2e-6bde-4d31-a697-2f4b70f2a178.png)

## SESSIONS

`GET /api/auth/`
* Returns the information for the logged in user

`POST /api/auth/signup`
* Signs a new user up

`POST /api/auth/login`
* Logs in a user

`DELETE /api/auth/`
* Logs out a user

## PRODUCTS

`GET /api/products`
* Returns all products

`GET /api/products/categories/:category` (---later---)
* Returns all products in a specific category

`GET /api/products/:id`
* Returns the product details of one product by product ID

`GET /api/products/current`
* Returns all products listed by the current user

`POST /api/products`
* List a new product

`PUT /api/products/:id`
* Edit a product listed by the current user

`DELETE /api/products/:id`
* Delete a product listed by the current user

## REVIEWS

`GET /api/products/:id/reviews`
* Returns all reviews for a specific product

`POST /api/products/:id/reviews`
* Add a new review for a specific product

`GET /api/reviews/current`
* Returns all reviews written by the current user

`PUT /api/reviews/:id`
* Edit a review written by the current user

`DELETE /api/reviews/:id`
* Delete a review written by the current user

## CART & ORDERS

`GET /api/cart-items`
* Return all products in the current user's shopping cart

`POST /api/cart-items/products/:id`
* Add a product to the current user's shopping cart

`PUT /api/cart-items/products/:id`
* Edit the quantity of a product in the current user's shopping cart

`DELETE /api/cart-items/products/:id`
* Delete a product from the current user's shopping cart

`DELETE /api/cart-items`
* Empty the current user's shopping cart
* Automatically empties cart when a new order is created (POST /api/orders + DELETE /api/cart-items)

----

`GET /api/orders`
* Return all orders placed by the current user

`GET /api/orders/:id`
* Return order details of one order by order ID

`POST /api/orders`
* Checkout cart and create a new order
* Automatically empties cart when a new order is created (POST /api/orders + DELETE /api/cart-items)

`PUT /api/orders/:id`
* Edit a recent order placed by the current user

`DELETE /api/orders/:id`
* Delete a recent order placed by the current user

## SEARCH & SORT

`GET /api/products/search:params`
* Return products whose name, description or details includes the search keywords
* Return products sorted by "New Arrivals"
* Return products sorted by "Prices, low to high"/ "Prices, high to low"


