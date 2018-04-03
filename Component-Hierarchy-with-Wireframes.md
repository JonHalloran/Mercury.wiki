## General
* App
  * Header
  * Main (All other components rendered here)
  * Footer 

## NavBar
* SessionBarContainer
  * Session Buttons
    * state: session
    

## Sessions
* SessionFormContainer
* Route: `#/login/`
  * SessionForm
![Sessions Wireframe](https://github.com/JonHalloran/Mercury/blob/master/app/assets/images/Wireframes/Login.png)


## Dashboard
* Route: `/`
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
* FriendsController
  * Friends
    * FriendsTabs
    * ShowFriends
    * FindFriends
    * InviteFriends
![Friends Wireframe](https://github.com/JonHalloran/Mercury/blob/master/app/assets/images/Wireframes/Friends.png)

## Search Routes
* Route: `#/routes/(search criteria)/`
* SearchForm
* MapResultsContainer
  * MapResults
* ListResultsContainer
  * ListResults
    * ListReultsItem

## Route
* Route: `#/route/:routeId/`
* RouteContainer
  * Route
![Route Show Page](https://github.com/JonHalloran/Mercury/blob/master/app/assets/images/Wireframes/RouteShowPage.png)

## Workout
* Route: `/workout/:workoutId/`
* WorkoutContainer
  * Workout
  * Comments
  * New Comment
