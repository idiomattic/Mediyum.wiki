## Database Schema

`users`
| column  |  data type | constraints  | details  |
|---|---|---|---|
| `id`  |  integer | null: false | primary key  |
| `name`  |  string | null: false |  indexed |
| `email`  |  string | null: false, unique: true |  indexed |
| `password_digest` | string | null: false |   |
| `session_token` | string | null: false |   |
| `created_at` | datetime | null: false |   |
| `created_at` | datetime | null: false |   |

`stories`
| column  |  data type | constraints  | details  |
|---|---|---|---|
| `id`  |  integer | null: false | primary key  |
| `title`  |  string | null: false |  indexed |
| `body`  |  text | null: false |   |
| `author_id` | integer| null: false | indexed, foreign_key |
| `created_at` | datetime | null: false |   |
| `created_at` | datetime | null: false |   |