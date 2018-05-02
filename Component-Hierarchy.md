# React Component Hierarchy with Wireframes 
## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * MainPage
    * Footer

## NavBar
* NavBar
  * Components:
  * SessionButtonsContainer + SessionButtons
  * State: session
<br>Note: All other components are rendered inside of MainPage

## Chirps
* ChirpIndexContainer + ChirpIndex
  * Route: /#/dashboard
  * State: chirps, users
  * Components:
    * ChirpIndexItem
    * State: chirps[:id], users[:id]