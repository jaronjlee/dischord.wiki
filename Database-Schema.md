## `users`

|**Column Name**|**Data Type**|**Details**|
|---|---|---|
|`id`|integer|not null, indexed, unique|
|`username`|string|not null|
|`session_token`|string|not null, indexed| 
|`password_digest`|string|not null| 
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|