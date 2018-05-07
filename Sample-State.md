```javascript
{
  entities: {
    poems: {
      1: {
        id: 1,
        title: "If"
        body: "If you can keep your head...",
        authorId: 11,
        annotationIds: [1, 2, 3, 4, 5],
        commentIds: [12, 23, 34],
        upvotes: 42,
        // currentUsersVote allows us to know whether to allow a user to up or downvote (up, down, null)
        currentUsersVote: null
      },
      2: {
        id: 2,
        title: "pity this busy monster, manunkind"
        body: "pity this busy monster, manunkind...",
        authorId: 25,
        annotationIds: [6, 7, 8, 9],
        commentIds: [45, 56, 67],
        upvotes: 45,
        currentUsersVote: "up"
      }
    },
    comments: {
      32: {
        id: 32,
        body: "this poem be the BEES KNEES Y'ALL",
        userId: "12",
        commentableId: "1",
        commentableType: "poem",
        voteScore: 122,
        currentUsersVote: "up"
      }, 
      44: {
        id: 44,
        body: "ugh like why does anybody even like this trash",
        userId: "99",
        commentableId: "4",
        commentableType: "annotation",
        voteScore: 22,
        currentUsersVote: "down"
      }
    },
    annotations: {
      122: {
        id: 122,
        body: "In this line the author is actually talking about grape jelly",
        userId: "6",
        parentPoemId: "7",
        lineId: "21",
        voteScore: 6,
        currentUsersVote: "down"
      }, 
      51: {
        id: 51,
        body: "Most people think the author's talking about a lover here, but it's really his dog",
        userId: "2",
        parentPoemId: "23",
        lineId: "2",
        voteScore: 67,
        currentUsersVote: "up"
      }
    },
    authors: {
      11: {
        id: 11,
        name: "Rudyard Kipling",
        birthDate: "December 30, 1865",
        deathDate: "January 18, 1936",
        bio: "A journalist, novelist, and poet...",
        poemIds: [32, 43, 54],
        //imgUrl: "blahblahblah"
      },
      25: {
        id: 25,
        name: "E.E. Cummings",
        birthDate: "October 14, 1894",
        deathDate: "September 3, 1962",
        bio: "Born in Masachussets...",
        poemIds: [68, 75, 46],
        //imgUrl: "blahblahblah"
    users: {
      11: {
        id: 11,
        username: "poem_fan_extraordinaire",
        //imgUrl: "blahblahblah"
      }
      57: {
        id: 57,
        username: "i_just_like_words",
        //imgUrl: "blahblahblah"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
    annotationForm: ["Annotation body cannot be blank"]
  },
  session: { id: 57 }
```