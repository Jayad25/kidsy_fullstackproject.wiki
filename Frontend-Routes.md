Our components are organized as follows:
* `Root`
     * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/products`
   * `ProductsIndex`
     * `ProductIndexItem`
* `/products/new`
  * `/ProductForm`
* `/products/:productId`
  * `/ProductShow`
* `/products/:productId/edit`
  * `/ProductForm`
* `/products/:productId/review/new`
  * `ReviewForm`
* `/products/:productId/review/:id/edit`
  * `ReviewForm`
* `/products/:productId/reviews`
  * `ReviewIndex`
* `/carts/new`
  * `/CartForm`
* `/carts/:id/edit`
  * `CartForm`
* `/carts`
  * `/CartsIndex`
    * `CartsIndexItem`


