## Backend Routes

### HTML

>`GET StaticPagesController#root`
***
### API Requests
`session`
>Sign In: `POST /api/session`

>Sign Out: `DELETE /api/session`

`users`
>Sign Up: `POST /api/users`

`stories`
>Return Stories Filtered by Params: `GET /api/stories`

>Return Specific Story: `GET /api/stories/:id`

>Publish New Story: `POST /api/stories`

>Update Specific Story: `PATCH /api/stories/:id`

>Delete Specific Story: `DELETE /api/stories/:id`

`comments`

>Save Comment to Story: `POST /api/stories/:story_id/comments`

>Update Specific Comment: `PATCH /api/comments/:id`

>Delete Specific Comment: `DELETE /api/comments/:id`


`follows`

>Follow Specific User: `POST /api/users/:user_id/follows`

>Unfollow Specific User: `DELETE /api/follows/:id`


`claps`

>Clap Specific Story/Comment: `POST /api/stories/:story_id/claps`

>Delete Specific Clap: `DELETE /api/comments/:id`

