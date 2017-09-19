React Component Hierarchy

Functional Component Hierarchy
* Root
    * App
        * NavBar
        * MainPage
        * Footer

* NavBar
    * Components:
       * SessionButtons
          * State: session

* CitiesShow
    * State: entities[:events]

* CitiesIndexContainer + CitiesIndex
    * Route: /cities
    * State: entities[cities]
    * Components:
        * CitiesIndexItem
           * State: cities[:id], cities[:name]


* DashboardContainer (does this work??)
    * AccountNav
    * EventsIndexContainer + EventsIndex (used for past, upcoming, hosted events)
        * Route: /events
        * State: entities[events]
        * Components:
          * EventsIndexItem
            * State: entities[:events], entities[:user]
    * AccountInfoContainer + AccountInfoContainer
        * Route: /account
        * State: entities[:users]
    * EventForm
      Route: /events/create


## Session
+ SessionFormContainer + SessionForm
  + Route: `/login` and `/signup`
  + State: `errors.login`
