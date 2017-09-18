React Component Hierarchy

Functional Component Hierarchy
* Root 
    * App
        * NavBar
        * MainPage 
        * Footer 


* NavBar
    * Components:
       * SessionButtonsContainer + SessionButtons (what's this?)
          * State: session //(what's this?)

*CitiesIndexContainer + CitiesIndex
    * Route: /cities
    * State: cities
    * Components:
        * CitiesIndexItem
           * State: cities[:id], cities[:name], ui(whats this???)
        * CityShow
           * entities[:events]

*City