## `users`

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|`id`|integer|not null, indexed, unique|
|`username`|string|not null|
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
| `server_name` | string    | not null, unique  |
| `owner_id`    | integer   | not null          |
|`created_at`   |datetime   |not null           |
|`updated_at`   |datetime   |not null           |
* index on `owner_id`
* `owner_id` references `users`


## `user_servers`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `user_id`          | integer   | not null, indexed |
| `server_id`        | integer   | not null, indexed |
* joins table to create many to many relationships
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
* `server_id` references `servers`

## `server_messages`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `server_id`   | integer   | not null          |
* `server_id` references `servers`


## `direct_messages`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null          |
| `user_id`     | integer   | not null, indexed  |
* `user_id` references `users`


## `user_direct_messages`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `user_id`     | integer   | not null, indexed |
| `direct_message_id`| integer   | not null, indexed |
