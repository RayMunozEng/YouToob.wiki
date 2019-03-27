## `users`
|column name|data type|details|
| --- | --- | --- |
|`id`|integer|not null, primary_key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`profile_img_url`|string|optional|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `username, unique: true` (unique if channel not implemented)
* index on `email, unique: true`
* index on `session_token, unique: true`

## `videos`
|column name|data type|details|
| --- | --- | --- |
|`id`|integer|not null, primary_key|
|`title`|string|not null|
|`description`|text|optional|
|`uploader_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `uploader_id` references `users` 
* index on `uploader_id`

## `likes`
|column name|data type|details|
| --- | --- | --- |
|`id`|integer|not null, primary_key|
|`liked?`|boolean|not null|
|`user_id`|integer|not null, indexed, foreign key|
|`video_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references `users`
* `video_id` references `videos`
* index on `[:video_id, :user_id], unique: true`
* index on `user_id`



## `comments`
|column name|data type|details|
| --- | --- | --- |
|`id`|integer|not null, primary_key|
|`body`|string|not null|
|`author_id`|integer|not null, indexed, foreign key|
|`video_id`|integer|not null, indexed, foreign key|
|`parent_comment_id`|integer|optional, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id` references `users`
* `video_id` references `videos`
* `parent_comment_id` references `comments`
* index on `author_id`
* index on `video_id`
* index on `parent_comment_id`

# Bonus Features
## `views`
|column name|data type|details|
| --- | --- | --- |
|`id`|integer|not null, primary_key|
|`viewer_id`|integer|not null, indexed, foreign key|
|`video_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `viewer_id` references `users`
* `video_id` references `videos`
* index on `viewer_id`
* index on `video_id`

## `channels`
|column name|data type|details|
| --- | --- | --- |
|`id`|integer|not null, primary_key|
|`name`|string|not null, indexed, unique|
|`user_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `name, unique: true`
* `user_id` references `users`
* index on `user_id`

## `subscriptions`
|column name|data type|details|
| --- | --- | --- |
|`id`|integer|not null, primary_key|
|`subscriber_id`|integer|not null, indexed, foreign key|
|`channel_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `subscriber_id` references `users`
* `channel_id` references `channels`
* index on `[:subscriber_id, :channel_id], unique: true`





