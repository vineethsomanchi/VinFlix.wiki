Shown below is the **database schema** for the VinFlix web application.
The schema can be found [here](https://dbdiagram.io/d/5cec23d81f6a891a6a6579da)

### `users`
| Column Name     | Data Type     | Details                   |
| :-------------- |:--------------| :-------------------------|
| id              | integer       | not null, PK              |
| email           | string        | not null, indexed, unique |
| password_digest | string        | not null                  |
| session_token   | string        | not null, indexed, unique |
| created_at      | datetime      | not null                  |
| modified_at     | datetime      | not null                  |

### `videos`
| Column Name     | Data Type     | Details                   |
| :-------------- |:--------------| :-------------------------|
| id              | integer       | not null, PK              |
| title           | string        | not null                  |
| year            | integer       | not null                  |
| maturity_rating | string        | not null                  |
| runtime         | string        | not null                  |
| description     | text          | not null                  |
| my_list         | boolean       | not null                  |
| director        | text          |                           |
| cast            | text          |                           |
| writer          | text          |                           |
| genre           | text          |                           |
| theme           | text          |                           |
| created_at      | datetime      | not null                  |
| modified_at     | datetime      | not null                  |

### `mylists`
| Column Name     | Data Type     | Details                       |
| :-------------- |:--------------| :-------------------------    |
| id              | integer       | not null, PK                  |
| user_id         | integer       | not null, FK, indexed, unique |
| created_at      | datetime      | not null                      |
| modified_at     | datetime      | not null                      |

### `list_videos`
| Column Name     | Data Type     | Details                       |
| :-------------- |:--------------| :-------------------------    |
| id              | integer       | not null, PK                  |
| list_id         | integer       | not null, FK, indexed, unique |
| video_id       | integer        | not null, FK, indexed, unique |
| created_at      | datetime      | not null                      |
| modified_at     | datetime      | not null                      |
