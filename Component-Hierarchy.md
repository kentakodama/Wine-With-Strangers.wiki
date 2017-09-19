React Component Hierarchy

Functional Component Hierarchy
* Root
    * App
        * NavBar
        * MainPage
        * Footer


* NavBar
    * Components:
       * SessionButtonsContainer + SessionButtons
          * State: session

* CitiesShow
    * State: entities[:events]

* CitiesIndexContainer + CitiesIndex
    * Route: /cities
    * State: entities[cities]
    * Components:
        * CitiesIndexItem
           * State: cities[:id], cities[:name]


* DashboardContainer + EventsIndex (does this work??)
    * Route: /myEvents
    * State: events
    * Components:
      * EventsIndexItem
        * State: entities[:events], entities[:user]


## Session
+ SessionFormContainer + SessionForm
  + Route: `/login` and `/signup`
  + State: `errors.login`
