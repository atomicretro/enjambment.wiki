```json
{
  entities: {
    chirps: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        authorId: 11,
        likes: 12,
        // currentUserLikes allows us to know whether to post or delete a user's like!
        currentUserLikes: false
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        authorId: 25,
        likes: 45,
        currentUserLikes: true
      },
      3: {
        id: 3,
        body: "mayhaps I will sleep for the winter",
        authorId: 25,
        likes: 16,
        currentUserLikes: true
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        imgUrl: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      }
      23: {
        id: 23,
        username: "blue_parakeet",
        imgUrl: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      25: {
        id: 25,
        username: "blue_toucan",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      57: {
        id: 57,
        username: "blue_hawk",
        imgUrl: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { id: 57 }
```