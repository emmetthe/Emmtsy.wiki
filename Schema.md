## `User`

| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  | not null, primary key  |
|  `username` | string  | not null, indexed, unique |
| `email`  |  string | 	not null, indexed, unique  |
|  `password_digest` |  string | not null  |
|  `session_token` | string  | not null, indexed, unique  |
|  `created_at` | datetime  | not null  |
|  `updated_at` |  datetime | not null  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `Products`
| column name  | data type  | details  |
|---|---|---|
| `id`  | integer  |  not null |
|  `description`| string  | not null |
|  `seller_id` | integer  |  not null, unique, indexed |
| `category_id`  | integer  | not null, unique, indexed  |
|  `product_name` | string  |not null, indexed|
| `price`  | integer  | not null |
|  `created_at` | datetime  | not null  |
|  `updated_at` |  datetime | not null  |
* index on: seller_id, unique: true
* index on: category_id, unique: true
* index on: product_name

## 