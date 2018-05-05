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
    * NewestPoemsItem
      * State: poems[:id], poems[:created_at], author[:name]
* TopPoemsContainer + TopPoems
  * Route: /#/
  * State: poems, authors
  * Components:
    * TopPoemsItem
      * State: poems[:id], poems[:upvotes], authors[:name]

![Wire frame for homepage](https://github.com/atomicretro/enjambment/blob/master/wireframe_files/enjambment_wireframe_homepage.png)

### Author Page
* AuthorBarContainer + AuthorBar
  * Route: /#/authors[:id]
  * State: authors
  * Components:
    * AuthorBarForegroundPic
      * State: authors[:id], authors[:picture]
    * AuthorBarBackgroundPic
      * State: authors[:id], authors[:picture]
* AuthorInfoContainer + AuthorInfo
  * Route: /#/authors[:id]
  * State: authors
  * Components:
    * AuthorNameItem
      * State: authors[:id], authors[:name]
    * AuthorInfoItem
      * authors[:id], authors[:bio]
* AuthorsPoemsContainer + AuthorsPoems
  * Route: /#/authors[:id]
  * State: authors, poems
  * Components:
    * AuthorsPoemsItem
      * State: authors[:id], poems[:name]

![Wire frame for author page](https://github.com/atomicretro/enjambment/blob/master/wireframe_files/enjambment_wireframe_authorpage.png)

### Poem Page
* AuthorBarContainer + AuthorBar
  * Route: /#/authors[:id]
  * State: authors, poems
  * Components:
    * AuthorBarForegroundPic
      * State: authors[:id], authors[:picture]
    * AuthorsBarInfo
      * State: authors[:id], authors[:name], poems[:title]
    * AuthorBarBackgroundPic
      * State: authors[:id], authors[:picture]
* PoemLyricsContainer + PoemLyrics
  * Route: /#/poems[:id]
  * State: poems[:id], poems[:lyrics], annotations[:poem_id], annotations[:line_id]
*PoemInfoContainer + PoemInfo
  * Route: /#/poem[:id]
  * State: poems, authors
  * Components:
    * PoemInfoItem
      * State: poems[:id], poems[:info]
    * PoemInfoItemAddForm
      * State: poems[:id], poems[:info]
    *OtherPoemsItem
      * State: authors[:id], poems[:id], poems[:title]
*CommentsContainer + Comments
  * Route: /#/poem[:id]
  * State: poems, users, comments, upvotes
  * Components:
    * CommentItem
      * State: poems[:id], users[:id], users[:name], comments[:id], comments[:body], upvotes[number]

![Wire frame for poem pages, no annotation sidebar](https://github.com/atomicretro/enjambment/blob/master/wireframe_files/enjambment_wireframe_poem.png)

### Poem Page with Annotations
* AuthorBarContainer + AuthorBar
  * Route: /#/authors[:id]
  * State: authors, poems
  * Components:
    * AuthorBarForegroundPic
      * State: authors[:id], authors[:picture]
    * AuthorsBarInfo
      * State: authors[:id], authors[:name], poems[:title]
    * AuthorBarBackgroundPic
      * State: authors[:id], authors[:picture]
* PoemLyricsContainer + PoemLyrics
  * Route: /#/poems[:id]
  * State: poems[:id], poems[:lyrics], annotations[:poem_id], annotations[:line_id]
* AnnotationsContainer + Annotations
  * Route: /#/poems[:id]/annotations[:id]
  * State: poems[:id], annotations[:id], annotations[:body] upvotes[:number]
*CommentsContainer + Comments
  * Route: /#/poem[:id]
  * State: poems, users, comments, upvotes
  * Components:
    * CommentItem
      * State: poems[:id], users[:id], users[:name], comments[:id], comments[:body], upvotes[number]

![Wire frame for poem pages, with annotation sidebar](https://github.com/atomicretro/enjambment/blob/master/wireframe_files/enjambment_wireframe_poem_annotated.png)