## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users/:user_id` - returns to the user's profile
* `POST /api/users` - creates new user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `product`
* `GET /api/products` - display of all products
* `GET /api/products/{search_input}` - products that match what was searched
* `GET /api/products/:id` - returns the product details of the product with that ID

### `cart`
* `GET /api/cart` - displays all items in cart
* `PATCH /api/cart/:id` - updates item amount in cart
* `DELETE /api/cart/:id` - removes item from cart
* `POST /api/:user_id/cart_item` - adds item to cart