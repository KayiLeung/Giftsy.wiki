## `users`

* `GET /api/users` - return the user information for the User Search feature
* `POST /api/users` - sign up

* `has_one :shopping_cart`
* `has_many :listings , through: :product`

## `session_token`
* `GET api/session_token` - return session_token
* `POST /api/session_token` - creates a session_token
* `DELETE /api/session_token` - remove session_token

## `products`

* `GET /api/products` - return relevant products(filtered by data/params)
* `GET /api/products/:id` - returns products 
* `POST /api/products` - creates a listing
* `PATCH /api/products/:id` - edit a listing
* `DELETE /api/products/:id` - remove a listing

* `belongs_to :order`
* `belongs_to :seller`
* `belongs_to :catergories`

## `shopping_cart`
* `POST /api/shopping_cart` - creates a shopping cart
* `GET /api/shopping_cart` - return shopping_cart
* `DELETE /api/products/:id` - remove shopping cart 

* `belongs_to :buyer`
* `has_many :products`

## `catergories`
* `GET /api/catergories` - return relevant catergories(filtered by data/params)
* `GET api/catergories` - retrun catergories
* `POST /api/catergories` - creates a catergory
* `DELETE /api/catergories/:id` - remove catergory

* `has_many :listed_products`



