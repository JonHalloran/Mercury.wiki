## General
* App
  * Header
  * Main (All other components rendered here)
  * Footer 

## NavBar
* SessionBarContainer
  * State: `session`
  * Session Buttons
    

## Sessions
* SessionFormContainer
* Route: `#/login/`
* State: `errors.login`
  * SessionForm
![Sessions Wireframe](https://github.com/JonHalloran/Mercury/blob/master/app/assets/images/Wireframes/Login.png)


## Dashboard
* Route: `/`
* State: `users`, `runs`
* UserSummaryConatainer
  * UserSummary
* ActivityFeedConatainer
  * ActivityFeed
    * CompletedRunsContainer
      * CompletedRuns
    * StatusUpdatesContainer
      * StatusUpdates
![Dashboard Wireframe](https://github.com/JonHalloran/Mercury/blob/master/app/assets/images/Wireframes/Dashboard.png)

## Create Route
* Route: `#/create_route/`
* State: `session`
* MapContainer
  * Map
    * MapControlToolbar
* RouteSidebarContainer
  * RouteSidebar
    * LocationSearch
    * RouteDetails
    * DirectionsAndNotes
![Create Route Wireframe](https://github.com/JonHalloran/Mercury/blob/master/app/assets/images/Wireframes/Create%20Route.png)

## Friends
* Route: `#/friends/` or `#/friends/search/`
* State: `users`
* FriendsController
  * Friends
    * FriendsTabs
    * ShowFriends
    * FindFriends
    * InviteFriends
![Friends Wireframe](https://github.com/JonHalloran/Mercury/blob/master/app/assets/images/Wireframes/Friends.png)

## Search Routes
* Route: `#/routes/(search criteria)/`
* State: `routes`
* SearchForm
* MapResultsContainer
  * MapResults
* ListResultsContainer
  * ListResults
    * ListReultsItem

## Route
* Route: `#/route/:routeId/`
* State: `routes`, `workouts`
* RouteContainer
  * Route
![Route Show Page](https://github.com/JonHalloran/Mercury/blob/master/app/assets/images/Wireframes/RouteShowPage.png)

## Workout
* Route: `/workout/:workoutId/`
* State: `workouts`, `comments`, `errors.workout`
* WorkoutContainer
  * Workout
  * Comments
  * New Comment
