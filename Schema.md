Put schema here
https://www.tablesgenerator.com/markdown_tables

# Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| routes          | string    |                           |
| friends         | string    |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- can have none/one/many routes // string? integer? will be array
- can have none/one/many friends // string? integer? will be array

# Routes
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| route_name  | string    | not null, indexed, unique      |
| creator_id  | string    | not null, indexed, foreign key |
| location    | string    | not null                       |
| distance    | integer   | not null                       |
| start_pos   | float     | not null                       |
| end_pos     | float     | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- `creator_id` references `user_id`
- index on `route_name, unique: true`
- index on `creator_id, unique: true`

# Friending / Friends list
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | string    | not null, indexed, foreign key |
| friends_id  | string    | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- `user_id` references current user's `user_id`
- `friends_id` references other user's `user_id`
- index on `friends_id, unique: true`

# Comments
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| body              | text      | not null                       |
| commentable_id    | integer   | not null, indexed, foreign key |
| commentable_type  | string    | not null, indexed, foreign key |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

// Polymorphic
- `commentable_id` references either `routes_id` or other table's instance
- `commentable_type` references either `route` or other table
- index on `commentable_id, unique: true`


# Cheers (bonus)
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | integer   | not null, primary key          |
| cheerable_id      | integer   | not null, indexed, foreign key |
| cheerable_type    | string    | not null, indexed, foreign key |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

// Polymorphic
- `cheerable_id` references route's or comment's `id`
- `cheerable_type` references `route` or `comment`
- index on `cheerable_id, unique: true`


# Goal (Bonus)
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| user_id     | string    | not null, indexed, foreign key |
| goal_type   | string    | not null                       |
| goal_number | integer   | not null                       |
| completed   | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- `user_id` references user's `id`
- index on `user_id, unique: true`