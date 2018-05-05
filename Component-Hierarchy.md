# React Component Hierarchy with Wireframes

### Functional Component Hierarchy
* Root
  * App
    * NavBar
    * Page
    * Footer

### NavBar
* NavBar (from left to right):
  * Search Field + Submit Search BTN
  * LOGO (doubling as Link to Homepage)
  * When signed out:
    * NewUserBTN + NewSessionBTN
  * When signed in:
    * SessionDestroyBTN

### Homepage
* FeaturedAuthorsContainer + FeaturedAuthors
  * Route: /#/
  * State: authors
  * Components:
    * FeaturedAuthorItem
    * State: authors[:id]
* NewestPoemsContainer + NewestPoems
  * Route: /#/
  * State: poems, authors
  * Components:
    * poems[:id], poems[:created_at], author[:name]
* TopPoemsContainer + TopPoems
  * Route: /#/
  * State: poems, authors
  * Components:
    * poems[:id], poems[:upvotes], authors[:name]

### Author Page
