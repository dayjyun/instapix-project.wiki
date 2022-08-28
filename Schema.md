# DB Schema

![Schema](https://instagram-clone-files.s3.us-west-1.amazonaws.com/Instagram-v3.png)

## `Users`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| first_name     | string(50)| not null              |
| last_name      | string(50)| not null              |
| email          | string    | not null, unique      |
| username       | string(30)| not null, unique      |
| password       | string    | not null              |
| bio            | string    |                       |
| session token  | string    | not null              |
| profile_image  | string    |                       |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |

## `Posts`
| Column Name | Data Type   | Details               |
| ----------- | ----------- | ----------------------|
| id          | integer     | not null, primary key |
| user_id     | integer     | not null, foreign key |
| caption     | string      | not null              |
| post_url    | text        | not null              |
| created_at  | date        | not null              |
| updated_at  | date        | not null              |
* `user_id` references `Users.id`

## `Comments`
| Column Name | Data Type   | Details               |
| ----------- | ----------- | ----------------------|
| id          | integer     | not null, primary key |
| post_id     | integer     | not null, foreign key |
| user_id     | integer     | not null, foreign key |
| body        | string      | not null              |
| created_at  | date        | not null              |
| updated_at  | date        | not null              |
* `post_id` references `Posts.id`
* `user_id` references `Users.id`

## `Likes`
| Column Name | Data Type   | Details               |
| ----------- | ----------- | ----------------------|
| id          | integer     | not null, primary key |
| user_id     | integer     | not null, foreign key |
| post_id     | integer     | not null, foreign key |
| created_at  | date        | not null              |
| updated_at  | date        | not null              |
* `user_id` references `Users.id`
* `post_id` references `Posts.id`

## `Follows`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| user_id    | integer   | foreign key, not null |
| follower_id   | integer   | foreign key, not null |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |
* `user_id` references `Users.id`
* `follower_id` references `Users.id`

## `Hashtags`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| hashtag_value  | string    | not null              |
| created_at     | date      | not null              |
| updated_at     | date      | not null              |

## `Post_Hashtags`
| Column Name    | Data Type | Details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| hashtag_id     | integer   | not null              |
| post_id        | integer   | not null              |
* `hashtag_id` references `Hashtags.id`
* `post_id` references `Posts.id`
