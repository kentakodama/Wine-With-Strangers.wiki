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

* CitiesIndexContainer + CitiesIndex
    * Route: /cities
    * State: cities
    * Components:
        * CitiesIndexItem
           * State: cities[:id], cities[:name], ui(whats this???)
        * CityShow
           * entities[:events]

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
