## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
**`users`**
- `GET /api/users/:id` - return user information
- `POST /api/users` - sign up

**`session`**
- `POST /api/session` - login
- `DELETE /api/session` - logout
- `GET /api/sessiom` - restore session

**`products`**
- `GET /api/products?category=` - return products by category

**`cart_items`**
- `GET api/cart_items` - list items in cart
- `POST api/cart_items/:id` - add items to cart
- `PATCH api/cart_items/:id` - update cart items
- `DELETE api/cart_items/:id` - remove cart items

**`wishlists`**
- `GET api/wishlists/:id` - return a wishlist of items
- `POST api/wishlists/:id` - create a wishlist
- `DELETE api/wishlists/:id` - delete a wishlist
- `PATCH api/wishlists/:id` - update a wishlist