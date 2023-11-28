## Backend Routes

### HTML
- **GET** `/` - `ProductsController#FrontendIndex`

### API Endpoints

#### Users
- **GET** `/api/users` - returns user information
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

#### Favorite Items
- **GET** `/api/favorite_items` - returns the user's favorite items
- **POST** `/api/favorite_items` - add a product to the favorites list
- **DELETE** `/api/favorite_items/:id` - remove a product from the favorites list

#### Purchase History
- **GET** `/api/purchase_history` - returns the user's purchase history
- **POST** `/api/purchase_history` - add a product to the purchase history

#### Session
- **POST** `/api/session` - create user session
- **DELETE** `/api/session' - end user session