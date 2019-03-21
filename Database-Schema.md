## Users
| Column name       |  Data Type        |   Details                     |
| :----:            | :----:            |    :----:                     |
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

