## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` modal:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` modal:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on the `/login` modals to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/login` modal:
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

* As a logged in or logged out user, I want to view a specific product and its comments.
  * When I'm on the `/products/:id` page:
    * I can view the details and comments of this product.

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


