# Backend
* `GET /`
  * Goes to root html page

### Api::UsersController
* `POST /api/users/`
  * Create new user
* `PATCH /api/users/:id/` 
  * Update user information
* `GET /api/users/:id/`
  * Get specific user information
* `GET /api/users/` 
  * Get information for a list of users (needed for finding friends)

### Api::SessionController
* `POST /api/session/`
  * Create new session (login)
* `DELETE /api/session/:id`
  * Logout

### Api::RoutesController
* `GET /api/routes/`
  * Get information for many routes
* `GET /api/routes/:id`
  * Get information for a specific route
* `POST /api/routes/`
  * Create new route

### Api::WorkoutsController
* `GET /api/routes/:route_id/workouts`
  * Get information for all workouts of a given route
* `GET api/workouts/:id`
  * Get information about a specific workout
* `POST /api/routes/:route_id/workouts`
  * Create a new workout base on given route

### Api::CommentsController

* `GET /api/workouts/:workout_id/comments`
  * Get all comments for a specific workout
* `POST /api/workouts/:workout_id/comments`
  * Comment on a specific workout
* `GET /api/comments/:id`
  * Get information for a specific comment
* `PATCH /api/comments/:id`
  * Update a specific comment
* `DELETE /api/comments/:id`
  * Delete a comment


# Frontend
* `/`
  * Will correspond to splash page or dashboard depending on login status.
* `/login`
  * Login/Session Page
* `/create_route/`
  * Create route page
* `/route/:routeId`
  * For showing information on a route
* `/friends/`
  * Friends page showing previous friends
* `/friends/search/`
  * Friends page showing search for friends
* `/search_routes/(search criteria)/`
  * A search for routes matching search criteria
* `/workout/:workoutId/`
  * A page showing information for a specific workout along with its comments