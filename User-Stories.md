Welcome to the Sephora-Clone wiki!

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
      * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
      * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
  * I can click on a Demo User button to log me in and allow me access as a normal user.
    * So that I can test the site's features and functionality without needing to stop and enter credentials.


### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

### ShoppingCart

* viewing cart(READ): 
  * As a logged in or logged out user I am able to view my cart. 

* Add to Cart(CREATE):
  * As a logged in or logged out user, I am able to shop throughout the website and add to my cart. 
    * When I'm on the / page:
      * I can add to my cart by pressing on the tile and opening up a modal that lets you add to your cart. or by clicking on the product itself, where it takes you to the product page and you are able to add to your cart.
      * When i am ready i can go to /basket and checkout the cart.

* As a logged out user I am also able to shop throughout the website and add to my cart. I am unable to checkout however, When i go to /basket and press checkout I will be prompted to login or sign up.

* Edit cart(EDIT):
  * As a logged in or logged out  user i am able to edit my cart by updating the quantity of products that a user decides to buy.

* Remove from Cart(DELETE):
  * I am also able to delete any product that I don't want to have in my cart by pressing on a link that says remove. 

### Reviews:
* Read Reviews(READ):
  * As a logged in or logged out user I am able to read the reviews of a product on the /products/:productId page.
    * However, if i am logged in, I will also have access to my own reviews /reviews where I can view them.
 
* Write a review (CREATE):
  * As a logged in user I am able to create a review for a product on the product's page. /product/:productId/reviews/new. 
  * If I am logged out and try to write a review I will be prompted to log in. 

* Edit a review (EDIT):
  * As a logged in user I am able to edit my review by going to /reviews/review:id/edit

* Delete a review (DELETE):
  * As a logged in user I am able to delete a review that I have written from the /products/:productId page.

    * I am also able to go to /review/review:id/delete where I can manage my reviews and delete them.

