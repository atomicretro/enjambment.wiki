## HTML
GET / StaticPagesController#root
## API Endpoints
### users
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### poems
* GET /api/poems - returns relevant poems (filtered by data / params)
* GET /api/poems/:id - returns poem
* POST /api/poems - creates a poem
* PATCH /api/poems/:id - edits a poem
* DELETE /api/poems/:id - removes a poem
### comments
* GET /api/poems[:id]/comments - returns all comments for a poem
* POST /api/poems[:id]/comments - creates a new comment on the poem
### annotations
* GET /api/poems[:id]/annotation/:id - returns specific annotation
* POST /api/poems[:id]/annotations - creates a new comment on the poem
### upvotes
* POST /api/poems/:id/upvote - upvote a poem
* POST /api/poems/:id/comment/:id/upvote - upvote a comment
* POST /api/poems/:id/annotation/:id/upvote - upvote an annotation
* How does one do downvotes???

## Frontend Routes
* / - home page
* /login
* /signup
* /authors/:id - author show
* /authors/new - create an author
* /poems/new - create a poem
* /poems/id - poem show
* /poems/id/edit - edit poem
* /poems/id/annotation/id - annotation show
* /poems/id/annotation/new - create annotation