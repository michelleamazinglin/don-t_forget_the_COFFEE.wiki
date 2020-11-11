## HTML
***
* `GET /` `StaticPagesController#root`

## API Endpoints
***

**`users`**
* `POST /api/users` - sign up
* `GET /api/users/:user_id` - new page

**`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

**`lists`**
* `POST /api/list` - create a new list
* `DELETE /api/list/:list_id` - delete a list
* `PATCH /api/list/:list_id` - update the name of list
* `GET /api/lists` - show all the lists

**`tasks`**
* `POST /api/task` - create a new task
* `DELETE /api/task/:task_id` - delete a task
* `PATCH /api/task/:task_id` - update info for a task
* `GET /api/tasks` - show all the tasks