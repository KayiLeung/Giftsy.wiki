# Backend Routes

## HTML
* `GET /`-`StaticPagesController#root`

# API Endpoints
### `users`

* `GET /api/users` - return the user information for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session_token` - login
* `DELETE /api/session_token` - logout

### `products`
* `GET /api/products` - return relevant products(filtered by data/params)
* `GET /api/products/:id` - returns products 
* `POST /api/products` - creates a listing
* `PATCH /api/products/:id` - edit a listing
* `DELETE /api/products/:id` - remove a listing

### `orders`
* `GET /api/orders` - return relevant orders
* `GET /api/orders/:id` - return specific order
* `POST /api/orders` - add a product
* `DELETE /api/orders/:id` - delete orders

### `catergories`
* `GET /api/catergories` - return relevant catergories
* `GET /api/catergories/:id` - retrun specific catergory
* `POST /api/catergories` - create a catergory
* `DELETE /api/catergories/:id` - remove catergory

### `ratings`
* `GET /api/ratings/` - return relevant ratings
* `GET /api/ratings/:id` - return specific catergory
* `POST /api/ratings/` - create a rating
* `PATCH /api/ratings/:id`- edit a rating
* `DELETE /api/ratings/:id` - delete a rating



