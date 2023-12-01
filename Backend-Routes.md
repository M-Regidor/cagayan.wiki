## Backend Routes

### HTML
- **GET** `/` - `ProductsController#FrontendIndex`

### API Endpoints

#### Users
- **POST** `/api/users` - create a new user
- **GET** `/api/users/:id` - returns information for a specific user
- **PATCH** `/api/users/:id` - update user information
- **DELETE** `/api/users/:id` - delete a user

#### Products
- **GET** `/api/products` - returns a list of products
- **GET** `/api/products/:id` - returns information for a specific product
- **POST** `/api/products` - create a new product
- **PATCH** `/api/products/:id` - update product information
- **DELETE** `/api/products/:id` - delete a product

#### Cart Items
- **GET** `/api/cartitems` - returns a list of all the items in cart
- **GET** `/api/cartitems/:id` - returns information for a specific product
- **POST** `/api/cartitem` - add a item to cart
- **PATCH** `/api/cartitem/:id` - update item quantity
- **DELETE** `/api/cartitem/:id` - delete a item from cart

#### Favorite Items
- **GET** `/api/favorite_items` - returns the user's favorite items
- **POST** `/api/favorite_items` - add a product to the favorites list
- **DELETE** `/api/favorite_items/:id` - remove a product from the favorites list

#### Purchased
- **GET** `/api/purchase_history` - returns the user's purchase history
- **POST** `/api/purchase_history` - add a product to the purchase history

#### Session
- **POST** `/api/session` - create user session
- **DELETE** `/api/session` - end user session