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
* `GET /api/users/:user_id/carts` -return all carts for user
* `GET /api/users/:user_id/carts/:id` -return cart for user

### `cart_items`
* `POST /api/carts/:cart_id/cart_items` -create cart_item for cart with product_id and cart_id
* `PATCH /api/carts/:cart_id/cart_items/:id` -update cart items for cart
* `GET /api/carts/:cart_id/cart_items` -return all cart items for cart