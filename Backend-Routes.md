## `session`
* `POST /api/session` login user
* `DELETE /api/session` logout user

## `users`
* `GET /api/users/:id` fetch a user
* `POST /api/users` create a user

## `videos`
* `GET /api/videos` fetch all videos
* `GET /api/videos/:id` fetch a video
* `POST /api/videos/` create a video
* `PATCH /api/videos/:id` edit a video
* `DELETE /api/videos/:id` delete a video

## `comments`
* `POST /api/videos/:video_id/comments` post a comment
* `DELETE /api/comments/:id` delete a comment