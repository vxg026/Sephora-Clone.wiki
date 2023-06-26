
<img width="916" alt="Screenshot 2023-06-12 at 9 57 31 PM" src="https://github.com/vxg026/Sephora-Clone/assets/123227925/0498ccdb-e48d-455d-9560-be9319666fd0">

###  Users
* GET /api/users/:id
  * returns the information for one user
### Sessions
* GET/api/auth
  * Returns the information for the logged in user
* GET/api/auth/signup
  * Signs a new user up
* GET/api/auth/login
  * Logs a user in
* DELETE /api/auth/
  * Logs a user out

### Cart
* GET /api/basket/
  * returns information about our basket/cart
* POST /api/basket/new
  * adds a new item to cart
* PUT /api/basket/product/:productId /edit
  *logged in user can update the quantity of the items that they want to add to their cart.
* DELETE /api/basket/product/:productId/delete
  *logged in user can remove an item from basket 

### Reviews
* GET /api/reviews/
  * returns all the reviews for that user
* POST /api/product/:productId/reviews/new
  * allows logged in user to leave a comment on a product
* PUT /api/reviews/:reviewId/edit
  * allows a logged in user to update a review that they have left.
* DELETE /api/reviews/:reviewId/delete
  * allows a user to remove a review that they have left 
