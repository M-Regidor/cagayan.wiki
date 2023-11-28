# Backend Routes

### Users

| Column Name       | Data Type | Details                      |
|-------------------|-----------|------------------------------|
| id                | bigint    | not null, primary key        |
| username          | string    | not null, indexed, unique    |
| email             | string    | not null, indexed, unique    |
| password_digest   | string    | not null                     |
| session_token     | string    | not null, indexed, unique    |
| created_at        | datetime  | not null                     |
| updated_at        | datetime  | not null                     |

**Indexes:**
- `index on username`, unique: true
- `index on email`, unique: true
- `index on session_token`, unique: true

**Associations:**
- `has_many :chirps`
- `has_many :likes`

### Products

| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| id                | bigint    | not null, primary key         |
| name              | string    | not null                      |
| description       | text      |                               |
| price             | integer   | not null                      |
| rating            | integer   |                               |
| category          | string    |                               |

### Carts

| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| id                | bigint    | not null, primary key         |
| user_id           | bigint    | not null, indexed, foreign key|
| product_id        | bigint    | not null, indexed, foreign key|
| quantity          | integer   |                               |

**Indexes:**
- `index on user_id`
- `index on product_id`

**Associations:**
- `belongs_to :user` (references users)
- `belongs_to :product`

### Favorite Items

| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| favorite_id       | bigint    | not null, primary key         |
| user_id           | bigint    | not null, indexed, foreign key|
| product_id        | bigint    | not null, indexed, foreign key|

**Indexes:**
- `index on user_id`
- `index on product_id`

**Associations:**
- `belongs_to :user`
- `belongs_to :product`

### Purchase History

| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| purchase_id       | bigint    | not null, primary key         |
| user_id           | bigint    | not null, indexed, foreign key|
| product_id        | bigint    | not null, indexed, foreign key|
| purchase_date     | datetime  | not null                      |

**Indexes:**
- `index on user_id`
- `index on product_id`

**Associations:**
- `belongs_to :user`
- `belongs_to :product`



