# Backend Routes

## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed video
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `videos`
* `GET /api/videos` - returns relevant videos (filtered by data/params)
* `GET /api/videos/:id` - returns video
* `POST /api/videos` - creates a video
* `PATCH /api/videos/:id` - edit a video
* `DELETE /api/videos/:id` - remove a video
### `likes`
* `POST /api/videos/:video_id/likes` - like/dislike a video
* `DELETE /api/videos/:video_id/likes` - remove like/dislike from a video
### `comments`
* `GET /api/videos/:video_id/comments` - returns video comments
* `POST /api/videos/:video_id/comments` - adds a comment to video
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment