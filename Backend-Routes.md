## `users`

* `GET /api/users` - return the user information for the User Search feature
* `POST /api/users` - sign up

* has_one :shopping_cart
* has_many :listings , through: :product

## `products`

* `GET /api/products` - return relevant products(filtered by data/params)
* `GET /api/products/:id` - returns products 
* `POST /api/products` - creates a listing
* `PATCH /api/products/:id` - edit a listing
* `DELETE /api/products/:id` - remove a listing

* belongs_to :order
* belongs_to :seller

## `shopping_cart`
* `POST /api/shopping_cart` - creates a shopping cart
* `GET /api/shopping_cart` - return   
* `DELETE /api/products/:id` - remove shopping cart 

* belongs_to :buyer
* has_many :products

