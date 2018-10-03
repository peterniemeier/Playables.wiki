# Database Schema

## `users`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`username`|string|not null, indexed, unique
`password`|string|not null, indexed
`password_digest`|string|not null
`session_token`|string|not null, indexed, unique
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `projects`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`title`|string|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `steps`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`project_id`|integer|not null, indexed
`body`|string|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `project_id` references `projects`

## `tags`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`name`|string|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `tags`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`name`|string|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `project_tags`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`project_id`|integer|not null, indexed
`tag_id`|integer|not null, indexed
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `project_id` references `projects`
* `tag_id` references `tags`

## `images`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`image`|blob|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `videos`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`video`|blob|not null
`created_at`|datetime|not null
`updated_at`|datetime|not null

## `comments`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`body`|string|not null
`user_id`|string|not null, indexed, unique
`project_id`|string|not null, indexed, unique
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `user_id` references `users`
* `project_id` references `projects`