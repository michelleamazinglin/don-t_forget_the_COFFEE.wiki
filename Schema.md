# Postgres Database Schema

***

### `users`
| **column name**     | **data type**  |  **details**              |
|---------------------|:--------------:|---------------------------|
|`id`                 |integer         | not null, primary key     |
|`first_name`         |string          | not null                  |
|`last_name`          |string          | not null                  |
|`email`              |string          | not null, unique, index   |
|`username`           |string          | not null, unique, index   |
|`password_digest`    |string          | not null                  |
|`session_token`      |string          | not null, unique, index   |
|`created_at`         |datetime        | not null                  |
|`updated_at`         |datetime        | not null                  |

> index on `username, unique: true`
>
> index on `email, unique: true`
>
> index on `session_token, unique: true`

***

### `lists`
| **column name**     | **data type**  |  **details**                  |
|---------------------|:--------------:|-------------------------------|
|`id`                 |integer         | not null, primary key         |
|`user_id`            |integer         | not null, foreign_key, index  |
|`title`              |string          | not null                      |
|`created_at`         |datetime        | not null                      |
|`updated_at`         |datetime        | not null                      |

> index on `user_id`
>
> `user_id` references `users`

***

### `tasks`
| **column name**     | **data type**  |  **details**                  |
|---------------------|:--------------:|-------------------------------|
|`id`                 |integer         | not null, primary key         |
|`list_id`            |integer         | not null, foreign_key, index  |
|`body`               |string          | not null                      |
|`completed`          |boolean         | not null                      |
|`created_at`         |datetime        | not null                      |
|`updated_at`         |datetime        | not null                      |

> index on `list_id`
>
> `list_id` references `lists`