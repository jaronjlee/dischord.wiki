## `users`

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|`id`|integer|not null, unique|
|`username`|string|not null, indexed, unique|
|`session_token`|string|not null, indexed| 
|`password_digest`|string|not null| 
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* index on `username`, unique: true
* index on `session_token`, unique: true


## `servers`

| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null, indexed |
| `server_name` | string    | not null          |
| `owner_id`    | integer   | not null, indexed |
|`created_at`   |datetime   |not null           |
|`updated_at`   |datetime   |not null           |
* index on `owner_id`
* `owner_id` references `users`


## `user_servers`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null, indexed |
| `user_id`          | integer   | not null, indexed |
| `server_id`        | integer   | not null, indexed |
* indexed on `user_id` and `server_id`
* unique `id`
* `user_id` references `users` 
* `server_id` references `servers` 

## `channels`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null, indexed |
| `channel_name`| string    | not null, indexed |
| `server_id`   | integer   | not null          |
| `created_at`  | datetime  | not null          |
| `updated_at`  | datetime  | not null          |
* indexed on `channel_name`
* `server_id` references `servers`

## `channel_messages`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null, indexed |
| `channel_id`  | integer   | not null, indexed |
| `author_id`   | integer   | not null, indexed |
| `body`        | text      | not null          |
| `created_at`  | datetime  | not null          |
* `author_id` references `users`
* `channel_id` references `channels`
* indexed on `author_id`


## `direct_messages`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null, indexed |
| `author_id`     | integer   | not null, indexed |
|`recipient_id` | integer    | not null, indexed |
| `body`        | text      | not null          |
| `created_at`  | datetime  | not null          |
* indexed on `owner_id` and `recipient_id`
* `author_id` references `users`
* `recipient_id` references `users`


