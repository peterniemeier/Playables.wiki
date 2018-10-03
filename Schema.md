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

## `media`
Column Name | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`project_id`|integer|not null, indexed
`image_id`|string|not null, indexed
`video_id`|string|not null, indexed
`created_at`|datetime|not null
`updated_at`|datetime|not null
* `project_id` references `projects`
* `image_id` references `videos`
* `image_id` references `images`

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