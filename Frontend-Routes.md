# Frontend Routes
+ `/`
  + `Splash`
  + `SessionForm` (modal allows user to sign in / sign up)
    + if logged in, the sign in/sign up buttons will show an avatar instead

+ `/users/:userId`
  + `UserShow`
  + `FavoritesIndex`
    + `FavoritesIndexItem` (can only favorite items on click if logged in)

+ `/shops/:shopId`
  + `ShopShow`
  + `ItemIndex`
    + `ItemIndexList`

+ `/items/:itemId`
  + `ItemShow`
  + `ReviewForm` (can only submit form if logged in)
  + `ReviewIndex`
    + `ReviewIndexItem`

+ `/cart?show_cart=:cartId`
  + `CartComponent`
  + `CartItemComponent`

+ `/category`
  + `CategoryIndex`

+ `/category/:categoryId`
  + `CategoryShow`