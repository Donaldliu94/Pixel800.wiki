## Users

| Column name       |  Data Type        |   Details                     |
| :----             | :----:            |    :----:                     |
| id                | integer           |  not null, primary key        |
| username          | string            |  not null, indexed, unique    |
| email             | string            |  not null, indexed, unique    |
| first_name        | string            |  not null                     |
| last_name         | string            |  not null                     |
| password_digest   | string            |  not null, indexed, unique    |
| session_token     | string            |  not null                     |
| created_at        | datetime          |  not null                     |
| modified_at       | datetime          |  not null                     |

* index on username, email, session_token unique: true


## Post Pictures

| Column name       |  Data Type        |   Details                          |
| :----             | :----:            |    :----:                          |
| id                | integer           |  not null, primary key             |
| user_id           | integer           |  not null, indexed, foreign_key    |
| photo_id          | integer           |  not null, indexed, foreign_key    |
| created_at        | datetime          |  not null                          |
| modified_at       | datetime          |  not null                          |


## Follows

| Column name       |  Data Type        |   Details                          |
| :----             | :----:            |    :----:                          |
| id                | integer           |  not null, primary key             |
| user_id           | integer           |  not null, indexed, foreign_key    |
| photo_id          | integer           |  not null, indexed, foreign_key    |
| created_at        | datetime          |  not null                          |
| modified_at       | datetime          |  not null                          |

* index on user_id, photo_id, unique: true
* user_id references users
* photo_id references photos



## Home Feed 

| Column name       |  Data Type        |   Details                     |
| :----             | :----:            |    :----:                     |
| id                | integer           |  not null, primary key        |
| followee_id       | string            |  not null, indexed, unique    |
| follower_id       | string            |  not null, indexed, unique    |
| created_at        | datetime          |  not null                     |
| modified_at       | datetime          |  not null                     |




## Profile Page 

| Column name       |  Data Type        |   Details                     |
| :----             | :----:            |    :----:                     |
| id                | integer           |  not null, primary key        |
| followee_id       | string            |  not null, indexed, unique    |
| follower_id       | string            |  not null, indexed, unique    |
| created_at        | datetime          |  not null                     |
| modified_at       | datetime          |  not null                     |