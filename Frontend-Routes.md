# Frontend Routes
* `/`
    * `Splash`
    * `SessionForm`

* `/users/:userId`
    * `UserShow`
    * `FavoritesIndex`
        * `FavoritesIndexItem`

* `/shops/:shopId`
    * `ShopShow`

* `/items/:itemId`
    * `ItemShow`
    * `ReviewForm`
    * `ReviewIndex`
        * `ReviewIndexItem`

* `/cart?show_cart=:cartId`
    * `CartComponent`
    * `ItemShow`

* `/category`
    * `CategoryIndex`

* `/category/:categoryId`
    * `CategoryShow`