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
| `user_id`          | integer   | not null, indexed |
| `server_id`        | integer   | not null, indexed |
* indexed on `user_id` and `server_id`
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

## `direct_messages`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null, indexed |
| `owner_id`     | integer   | not null, indexed |
|`recipient_id` | integer    | not null, indexed |
* indexed on `owner_id` and `recipient_id`
* `owner_id` references `users`
* `recipient_id` references `users`

## `messages`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null, indexed |
| `author_id`   | integer   | not null, indexed |
| `body`        | text      | not null          |
| `created_at`  | datetime  | not null          |
* `author_id` references `users`
* indexed on `author_id`


## `channel_messages`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `message_id`  | integer   | not null, indexed |
| `channel_id`  | integer   | not null, indexed |
* `message_id` references `messages`
* `channel_id` references `channels`
* indexed on `channel_id` and `message_id`

## `direct_message_messages`
| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `message_id`      | integer   | not null, indexed |
| `direct_message_id`  | integer   | not null, indexed |
* `message_id` references `messages`
* `direct_message_id` references `direct_messages`
* indexed on `direct_message_id` and `message_id`

