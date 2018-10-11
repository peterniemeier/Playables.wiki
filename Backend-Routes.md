## HTML
* `GET` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `projects`
* `GET /api/projects` - displays all projects (filtered by tags)
* `GET /api/projects/:project_id` - individual project show page
* `POST /api/projects` - creates project
* `PATCH /api/projects/:project_id` - edit a project
* `DELETE /api/projects/:project_id` - remove project
### `comments`
* `GET /api/projects/project_id/comments` - displays comments for a project
* `POST /api/projects/project_id/comments` - creates comment