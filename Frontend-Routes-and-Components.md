## Organization for Frontend Components:

* Root
  * App
    * `searchBar`    
    * `navBar`
    * [Main Component]

## If not logged in:

The main section in the splash page will say "Explore one-of-a kind finds from independent makers"
"signin" icon in the top right corner, if clicked, a modal page pop up for user sign-in or for new user to register
* `/`
  * `splashContent`
    * `signin`

## Either
* `/`
  * `searchBar`   
  * `navBar`
  * `productsGallery`
* `/product/:id`
  * `ProductProfile`
  * `Rating`
* `/shopping_cart`
  * `cartDetails`
* `/search/`
  * `searchResults`



## If logged in:
The main section in the splash page will say "Welcome Back, `fname`!"
The sign-in icon will be changed as user profile icon, if clicked, dropdown pop up
* `/`
  * redirect to `splashContent`
* `/account`
  *`userinfo`

* `/checkout`
  * `productsDetails`

## Modals:
* signup/loggin