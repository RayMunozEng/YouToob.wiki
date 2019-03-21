## users
|column name|data type|details|
| --- | --- | --- |
|id|integer|not null, primary_key|
|username|string|not null, indexed|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## videos
|column name|data type|details|
| --- | --- | --- |
|id|integer|not null, primary_key|
|title|string|not null, indexed|
|description|text|optional|
|channel_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## likes
|column name|data type|details|
| --- | --- | --- |
|id|integer|not null, primary_key|
|liked?|boolean|not null|
|liker_id|integer|not null, indexed, foreign key|
|video_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## comments
|column name|data type|details|
| --- | --- | --- |
|id|integer|not null, primary_key|
|body|string|not null|
|author_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|


