# Backend Routes
## HTML
 - `GET /` `StaticPagesController#root`

## API Endpoints
### `session`
  - `POST /api/session` - log in
  - `DELETE /api/session` - log out

### `users`
  - `GET /api/users` - returns multiple users info such as name and routes
  - `POST /api/users` - Sign up page
  - `GET /api/users/:id` - returns a user's info

### `routes`
  - `GET /api/routes` 
    - route's home page (gets all routes that belong to user)  
    - search bar for routes (gets list of routes that matches with search keywords)
  - `GET /api/routes/:id` - returns a specific route
  - `POST /api/routes` - creates a route
  - `PATCH /api/routes/:id` - edits/updates a route
  - `DELETE /api/routes/:id` - deletes a route

### `friending/friends`
  - `GET /api/friends` - return all friends
  - `GET /api/friends/:id` - obtaining 1 friend's info will be `GET /api/users/:id`'s job
  - `POST /api/friends` - adds a user to friends list
  - `DELETE /api/friends/:id` - deletes a user from friends list

### `comments`
  - `POST /api/comments` - Post a comment
  - `DELETE /api/comments/:id` - Delete a comment

### `cheers` (bonus)
  - `POST /api/cheers` - Post a cheer
  - `DELETE /api/cheers/:id` - Delete a cheer

### `goal` (bonus)
  - `GET /api/goal` - goal's home page / search bar for goal 
  - `GET /api/goal/:id` - returns a specific goal
  - `POST /api/goal` - creates a goal
  - `PATCH /api/goal/:id` - edits/updates a goal
  - `DELETE /api/goal/:id` - deletes a goal