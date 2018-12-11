## HTML
* `GET` StaticPagesController#root
## API EndPoints
 ### `users`
* `GET /api/users` -return users information
* `POST /api/users` -Signup

### `session`

* `POST /api/session` -login
* `DELETE /api/session` -logout

### `products`

* `GET /api/products` -return all products
* `GET /api/products/:id` -return product
* `POST /api/products` -create a product
* `PATCH /api/products/:id` -edit a product


### `reviews`
 * `POST /api/products/:product_id/reviews` -create new review for product
 * `PATCH /api/products/:product_id/reviews/:id/edit` -update review
 * `DELETE /api/products/:product_id/reviews/:id` -delete review

### `cart`
* `GET /api/users/carts/:id` -return cart for user
* `POST /api/users/cart` -create cart for user with product_id and user_id
* `PATCH /api/users/cart/:id` -update cart items for user 
