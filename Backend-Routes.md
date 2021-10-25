# Backend Routes
## HTML
+ `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `items`
+ `GET /api/items` - returns all relevant items
+ `GET /api/items/:id` - returns a specific item

### `reviews`
+ `GET /api/items/:id/reviews` - returns all reviews of an item
+ `POST /api/items/:id/reviews` - creates a review for an item
+ `PATCH /api/reviews/:id` - edits a review
+ `DELETE /api/reviews/:id` - deletes a review

### `carts`
+ `GET /api/carts/:id` - returns user's cart

### `cart_items`
+ `GET /api/cart_items` - returns user's list of cart items
+ `POST /api/cart_items` - creates a cart item
+ `DELETE /api/cart_items/:id` - removes a cart item

### `categories`
+ `GET /api/categories` - returns all relevant categories
+ `GET /api/categories/:id` - returns a specific category

### `favorites`
+ `POST /api/favorites` - favorite an item
+ `DELETE /api/favorites` - remove an item from favorites