# Backend
* '/'
  * Goes to root html page

### Api::UsersController
* '/api/users/' - POST
  * Create new user
* '/api/users/:userId/' - PATCH
  * Update user information
* '/api/users/:userId/' - GET
  * Get specific user information
* '/api/users/' - GET
  * Get information for a list of users (needed for finding friends)

### Api::SessionController
* '/api/session/' - POST
  * Create new session (login)
* '/api/session/:sessionId' - DELETE
  * Logout

### Api::RoutesController
* '/api/routes/' - GET
  * Get information for many routes
* '/api/routes/:routeId' - GET
  * Get information for a specific route
* '/api/routes/' - POST
  * Create new route

### Api::WorkoutsController
* '/api/routes/:routeId/workouts' - GET
  * Get information for all workouts of a given route
* 'api/workouts/:workoutId' - GET
  * Get information about a specific workout
* '/api/routes/:routeId/workouts' - POST
  * Create a new workout base on given route

###Api::CommentsController
* '/api/workouts/:workoutId/comments' - GET
  * Get all comments for a specific workout
* '/api/workouts/:workoutId/comments' - POST
  * Comment on a specific workout
* '/api/comments/:commentId' - GET
  * Get information for a specific comment
* '/api/comments/:commentId' - PATCH
  * Update a specific comment
* '/api/comments/:commentId' - DELETE
  * Delete a comment


# Frontend
* '/'
  * Will correspond to splash page or dashboard depending on login status.
* '/login'
  * Login/Session Page
* '/create_route/'
  * Create route page
* '/friends/'
  * Friends page showing previous friends
* '/friends/search/'
  * Friends page showing search for friends
* '/search_routes/(search criteria)/'
  * A search for routes matching search criteria
* '/workout/:workoutId/'
  * A page showing information for a specific workout along with its comments