## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the profile dropdown menu.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.

## Products

### Viewing products

* As a logged in or logged out user, I want to browse all products.
  * When I'm on the `/products` page:
    * I can view all the products.

* As a logged in or logged out user, I want to view a specific product and its reviews.
  * When I'm on the `/products/:id` page:
    * I can view the details and reviews of this product.

* As a logged in user, I want to view all the products listed by me.
  * When I'm on the `/my-products` page:
    * I can view all the products listed by me.
      * So that I can review all the products I have listed.

### Listing a new product

* As a logged in user, I want to be able to list a new product.
  * When I'm on the `/new-product` page:
    * I can create and list a new product for sale.
      * The new product I listed can be seen on the `/products` page.


### Updating a product

* As a logged in user, I want to be able to update the products I listed.
  * When I'm on the `/my-products` page:
    * I can click on the "edit" button by the product listing I wish to modify:
      * So I could make permanent changes to a product listing I have posted via a modal.


### Deleting a product

* As a logged in user, I want to be able to delete the products I listed.
  * When I'm on the `/my-products` page:
    * I can click on the "delete" button by the product listing I wish to delete:
      * So I could permanently delete a product listing I have posted.


## Reviews

### Viewing reviews

* As a logged in or logged out user, I want to view the reviews of a specific product.
  * When I'm on the `/products/:id` page:
    * I can view the reviews of this product.
      * So that I can have a better understanding of the products and make informed purchases.

* As a logged in user, I want to view all the reviews written by me.
  * When I'm on the `/my-reviews` page:
    * I can view all the reviews left by me.
      * So that I can review them.

### Adding a new review

* As a logged in user, I want to be able to write a new review for products that I have purchased.
  * When I'm on the `/orders/:id` page:
    * I can leave a review for the products I have ordered.
      * So that I can provide feedback for the product via a modal.

### Updating a review

* As a logged in user, I want to be able to update a review written by me.
  * When I'm on the `/my-reviews` page:
    * I can click on the "edit" button by the review I wish to modify:
      * So I could make permanent changes to a review I have written via a modal.

### Deleting a review

* As a logged in user, I want to be able to delete a review I wrote.
  * When I'm on the `/my-reviews` page:
    * I can click on the "delete" button by the review I wish to delete:
      * So I could permanently delete a review I have posted.

## Cart & Orders

### Adding a product to my shopping cart

* As a logged in user, I want to be able to add an item to my shopping cart.
  * When I'm on the `/products/:id` page:
    * I can select the quantity and click on the "ADD TO CART" button:
      * So I could add that number of this product to my shopping cart.

### Viewing my shopping cart

* As a logged in user, I want to be able to view the items in my shopping cart.
  * When I'm on the `/cart` page:
    * I can see a list of products and their corresponding quantity that are currently in my cart.
    * I can see the subtotal of my cart.

### Editing my shopping cart

* As a logged in user, I want to be able to edit the quantity of an item currently in my shopping cart.
  * When I'm on the `/cart` page:
    * I can enter a number and click on the "update" button by the product I wish to update the quantity of:
      * So I could update the quantity of this item that is in my cart.
      * The item total as well as the subtotal of my cart will update accordingly.

### Deleting an item in my shopping cart

* As a logged in user, I want to be able to delete an item currently in my shopping cart.
  * When I'm on the `/cart` page:
    * I can click on the "remove" button by the product I wish to delete:
      * So I could remove this item from my cart.
      * The subtotal of my cart will update accordingly.

### Creating a new order

* As a logged in user, I want to be able to checkout items currently in my shopping cart and create a new order.
  * When I'm on the `/cart` page:
    * I can click on the "checkout" button:
      * So I could checkout the items in my shopping cart.
      * My current shopping cart will be emptied, and a new order will be created.
      * I will be directed to the `/orders/:id` page, where I can view, edit, or cancel this newly created order.

### Viewing my order history

* As a logged in user, I want to view a list of all the orders placed by me.
  * When I'm on the `/my-orders` page:
    * I can view my order history.
      * So that I can review all the products I have listed.
      * When I click on the "view order details" button by an order:
        * I will be directed to the `/orders/:id` page, where I can view the details of this order.
        * If this order was placed recently, I have the option to edit or cancel this order.

### Updating my order:

* As a logged in user, I want to be able to edit a recently placed order.
  * When I'm on the `/orders/:id` page:
    * If this order was placed recently, I have the option to click on the "edit order" button:
      * So that I can edit the quantity of each product in this order.
      * The subtotal of this order will be updated accordingly.

### Deleting my order:

* As a logged in user, I want to be able to cancel a recently placed order.
  * When I'm on the `/orders/:id` page:
    * If this order was placed recently, I have the option to click on the "cancel order" button:
      * So that I can cancel this order if I change my mind.
    

## Search & Sort

### Search bar

* I want to be able to search products by the keywords that I enter
  * When I'm on any page:
    * I could search products by entering keywords in the search bar located in the navigation bar.
      * So that I could find the products that I need.

### Sort products

* I want to be able to sort the products by "price, high to low", "price, low to high" or "new arrivals".
  * When I'm on the `/products` page:
    * I can sort the products by price or new arrivals.
      * So I can find the products most suitable for my needs.
