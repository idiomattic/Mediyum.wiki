## Database Schema

## `users`
| column  |  data type | constraints  | details  |
|---|---|---|---|
| `id`  |  integer | null: false | primary key  |
| `name`  |  string | null: false |  indexed |
| `email`  |  string | null: false, unique: true |  indexed |
| `password_digest` | string | null: false |   |
| `session_token` | string | null: false |   |
| `created_at` | datetime | null: false |   |
| `created_at` | datetime | null: false |   |
* `has_many :stories`
* `has_many :comments`
* `has_many :follows`
* `has_many :followers`
* `has_many :yums`

## `stories`
| column  |  data type | constraints  | details  |
|---|---|---|---|
| `id`  |  integer | null: false | primary key  |
| `title`  |  string | null: false |  indexed |
| `body`  |  text | null: false |   |
| `author_id` | integer| null: false | indexed, foreign_key |
| `created_at` | datetime | null: false |   |
| `created_at` | datetime | null: false |   |
* `belongs_to :author` (through `author_id`)
* `has_many :comments`
* `has_many :yums`

## `comments`
| column  |  data type | constraints  | details  |
|---|---|---|---|
| `id`  |  integer | null: false | primary key  |
| `body`  |  text | null: false |   |
| `commenter_id` | integer| null: false | foreign_key |
| `story_id` | integer| null: false | indexed, foreign_key |
| `created_at` | datetime | null: false |   |
| `created_at` | datetime | null: false |   |
* `belongs_to :commenter` (through `commenter_id`)
* `belongs_to :story` (through `story_id`)
* `has_many :yums`

## `follows`
| column  |  data type | constraints  | details  |
|---|---|---|---|
| `id`  |  integer | null: false | primary key  |
| `follower_id` | integer| null: false | indexed, foreign_key |
| `followee_id` | integer| null: false | indexed, foreign_key |
| `created_at` | datetime | null: false |   |
| `created_at` | datetime | null: false |   |
* `belongs_to :follower` (through `follower_id`)
* `belongs_to :followee` (through `followee_id`)
* `has_many :claps`

## `yums`
| column  |  data type | constraints  | details  |
|---|---|---|---|
| `id`  |  integer | null: false | primary key  |
| `yummer_id` | integer| null: false | indexed, foreign_key |
| `story_id` | integer| null: false | indexed, foreign_key |
| `comment_id` | integer|  | indexed, foreign_key |
| `created_at` | datetime | null: false |   |
| `created_at` | datetime | null: false |   |
* `belongs_to :yummer` (through `yummer_id`)
* `belongs_to :story` (through `story_id`)
* `belongs_to :comment, optional: true` (through `comment_id`)