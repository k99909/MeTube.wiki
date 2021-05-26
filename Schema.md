## `users`

| column name   | data type     |details        |
| ------------- |:-------------:|:--------------|
| `id`            | integer       | not null, primary key         |
| `first_name`    | string        | not null, indexed        |
| `last_name`     | string        | not null, indexed        |
| `username`      | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique|
| `profile_picture_url` | string | |
| `created_at` | datetime | not null| 
| `updated_at` | datetime | not null|
* Index on username, unique: true
* Index on email, unique: true
* Index on session_token, unique: true
 * `user` has many `videos`
 * `user` has `comments`
 * `user` has liked `videos`
 * `user` has liked `comments`

## `videos`

| column name   | data type     |details        |
| ------------- |:-------------:|:--------------|
| `id` | int | not null, primary key|
| `title` | string | not null |
| `description` | string | not null |
| `uploader_id` | integer | not null, foreign key, indexed|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `uploader_id` references `users`
* `video` has many `comments`
* `video` has many `likes`
* `video` has many `views`


## `views`

| column name   | data type     |details        |
| ------------- |:-------------:|:--------------|
|`id`| integer | not null, primary key|
|`viewer_id`| integer | not null, indexed, foreign key(users)|
|`video_id`| integer | not null, indexed, foreign key(videos)|
|`created_at`| datetime | not null|
|`updated_at`| datetime | not null|

## `comments`

| column name   | data type     |details        |
| ------------- |:-------------:|:--------------|
|`id`| integer| not null, primary key|
|`commenter_id`| integer| not null, foreign key(users), indexed|
|`video_id`| integer| not null, foreign key(videos), indexed|
|`created_at`| datetime| not null|
|`updated_at`| datetime| not null|
|`body`| string | not null|
* `comment` has many `likes`


## `likes`

| column name   | data type     |details        |
| ------------- |:-------------:|:--------------|
|`id`| integer| not null, primary key|
|`liker_id`| integer| not null, foreign key(users), indexed|
|`liked_id`| integer| not null, foreign key(videos)|
|`created_at`| datetime| not null|
|`updated_at`| datetime| not null|

