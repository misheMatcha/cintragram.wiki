# Database Schema

## `users`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| name           | string        | not null, indexed         |
| username       | string        | not null, indexed, unique |
| email          | string        | not null, indexed, unique |
| password_digest| string        | not null, indexed, unique |
| session_token  | string        | not null, indexed, unique |
| website        | string        |                           |
| bio            | string        |                           |
| gender         | string        |                           |
| post_id        | integer       | not null, indexed         |
| comment_id     | integer       | not null, indexed         |
| like_id        | integer       | not null, indexed         |
| follow_id      | integer       | not null, indexed         |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |

## `posts`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| photo          | string        |                           |
| caption        | string        |                           |
| location       | string        |                           |
| user_id        | integer       | not null, indexed         |
| comment_id     | integer       | not null, indexed         |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |

## `comments`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| comment        | string        |                           |
| user_id        | integer       | not null, indexed         |
| post_id        | integer       | not null, indexed         |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |

## `likes`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| user_id        | integer       | not null, indexed         |
| post_id        | integer       | not null, indexed         |
| comment_id     | integer       | not null, indexed         |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |

## `follows`
| column name    | data type     | details                   |
| -------------  | ------------- | :---------------------    |
| id             | integer       | not null, primary key     |
| user_id        | integer       | not null, indexed         |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |