## Backend Routes

# HTML

`GET StaticPagesController#root`
***
# API Requests
## `session`
* `POST /api/session` - Sign In

* `DELETE /api/session` - Sign Out

## `users`
* `POST /api/users` - Sign Up

## `stories`
* `GET /api/stories` - Return Stories Filtered by Params

* `GET /api/stories/:id` - Return Specific Story

* `POST /api/stories` - Publish New Story

* `PATCH /api/stories/:id` - Update Specific Story

* `DELETE /api/stories/:id` - Delete Specific Story

## `comments`

* `POST /api/stories/:story_id/comments` - Save Comment to Story

* `PATCH /api/comments/:id` - Update Specific Comment

* `DELETE /api/comments/:id` - Delete Specific Comment


## `follows`

* `POST /api/users/:user_id/follows` - Follow Specific User

* `DELETE /api/follows/:id` - Unfollow Specific User


## `claps`

* `POST /api/stories/:story_id/claps` - Clap Specific Story/Comment

* `DELETE /api/comments/:id` - Delete Specific Clap

