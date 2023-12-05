# Schema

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


### Products

| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| id                | bigint    | not null, primary key         |
| name              | string    | not null                      |
| description       | text      | not null                      |
| price             | float     | not null                      |
| rating            | float     | not null                      |
| category          | string    | not null                      |
| created_at        | datetime  | not null                      |
| updated_at        | datetime  | not null                      |

**Associations:**
- `has_many :reviews`


### CartItems

| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| id                | bigint    | not null, primary key         |
| user_id           | bigint    | not null                      |
| product_id        | bigint    | not null                      |
| quantity          | integer   | not null                      |
| created_at        | datetime  | not null                      |
| updated_at        | datetime  | not null                      |

**Indexes:**
- `index on user_id`
- `index on product_id`

**Associations:**
- `belongs_to :user`
- `belongs_to :product`

### Reviews

| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| id                | bigint    | not null, primary key         |
| body              | text      | not null                      |
| user_id           | bigint    | not null, indexed, foreign key|
| product_id        | bigint    | not null, indexed, foreign key|
| created_at        | datetime  | not null                      |
| updated_at        | datetime  | not null                      |

**Indexes:**
- `index on user_id`
- `index on product_id`

**Associations:**
- `belongs_to :user`
- `belongs_to :product`



### Favorite Items

| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| id                | bigint    | not null, primary key         |
| user_id           | bigint    | not null, indexed, foreign key|
| product_id        | bigint    | not null, indexed, foreign key|
| created_at        | datetime  | not null                      |
| updated_at        | datetime  | not null                      |

**Indexes:**
- `index on user_id`
- `index on product_id`

**Associations:**
- `belongs_to :user`
- `belongs_to :product`

### Purchase History

| Column Name       | Data Type | Details                       |
|-------------------|-----------|-------------------------------|
| id                | bigint    | not null, primary key         |
| user_id           | bigint    | not null, indexed, foreign key|
| product_id        | bigint    | not null, indexed, foreign key|
| purchase_date     | datetime  | not null                      |
| created_at        | datetime  | not null                      |
| updated_at        | datetime  | not null                      |

**Indexes:**
- `index on user_id`
- `index on product_id`

**Associations:**
- `belongs_to :user`
- `belongs_to :product`



