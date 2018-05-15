## HTML
GET / StaticPagesController#root
## API Endpoints
### users
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### poems
* GET /api/poems/top (or newest, etc.) - returns relevant poems
  * OR: GET /api/poems?top (or newest, etc.)
* GET /api/poems/:id - returns poem
* POST /api/poems - creates a poem
* PATCH /api/poems/:id - edits a poem
* DELETE /api/poems/:id - removes a poem
### comments
* POST /api/poems[:id]/comments - creates a new comment on the poem
### annotations
* GET /api/annotation/:id - returns specific annotation
* POST /api/annotations - creates a new annotation
### upvotes
* POST /api/poems/:id/upvote - upvote a poem
* DELETE /api/poems/:id/upvote - un-upvote a poem
* POST /api/comments/:id/upvote - upvote a comment
* DELETE /api/comments/:id/upvote - un-upvote a comment
* POST /api/annotations/:id/upvote - upvote a annotations
* DELETE /api/annotations/:id/upvote - un-upvote a annotations

----
* POST /api/poems/:id/downvote - downvote a poem
* DELETE /api/poems/:id/downvote - un-downvote a poem
* POST /api/comments/:id/downvote - downvote a comment
* DELETE /api/comments/:id/downvote - un-downvote a comment
* POST /api/annotations/:id/downvote - downvote a annotations
* DELETE /api/annotations/:id/downvote - un-downvote a annotations

## Frontend Routes
* / - home page
* /authors/:id - author show
* /authors/new - create an author
* /poems/new - create a poem
* /poems/:id - poem show
* /poems/:id/annotation/:id - annotation show