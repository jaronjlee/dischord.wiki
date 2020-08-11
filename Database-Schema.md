## `users`

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|`id`|integer|not null, indexed, unique|
|`username`|string|not null|
|`session_token`|string|not null, indexed| 
|`password_digest`|string|not null| 
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## `servers`

| Column Name   | Data Type | Details           |
|---------------|-----------|-------------------|
| `id`          | integer   | not null, indexed |
| `server_name` | string    | not null, unique  |
| `owner_id`    | integer   | not null          |
| `member_id`   | integer   | not null          |
|`created_at`   |datetime   |not null           |
|`updated_at`   |datetime   |not null           |

## `channels`
