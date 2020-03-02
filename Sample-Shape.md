```JavaScript
{

  entities: {

    users: {
      11: {
        id: 11,
        email: "eater@yahoo.com"
        picUrl: eater.jpg
      },
      25: {
        id: 25,
        email: "traveler@yahoo.com",
        picUrl: traveler.jpg      
      }
    }

    follows:{ 
      11: {
        followers: [25,10],
        following: [25,20]
      },
      25: {
        followers: [11,10],
        following: [11,20]
      }
    },

    pins: {
      1: {
        id: 1,
        title: “love this place”,
        body: "this is a perfect place for winter",
        image: "winter.jpg"
        boardIds: [1, 2],
        userIds: [11,25],
      },
      2: {
        id: 2,
        title: “pasta recipe”,
        body: "easy and quick recipe for those who love cooking ",
        image: "pasta.jpg"
        boardIds: [3],
        usersIds: [25],
      },
      
    boards: {
      1: {
        id: 1,
        name: “Place”,
        body: "Nice Place",
        pinIds: [1, 3],
        usersIds: [11],
      },
      2: {
        id: 2,
        name: “Food”,
        body: "Good Food",
        pinIds: [2],
        usersIds: [11], 
      }
    },

    likes: {
      10: {
        pinId: 11,
        userId: 1,
      },
      11: {
        pinId: 25,
        userId: 1,
      }
    },

    comments: {
      10: {
        pinId: 1,
        userId: 11,
        body: "Nice"
      },
      11: {
        pinId: 1,
        userId: 25,
        body: "Good"
      },
    }
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect email/password combination"],
    pinForm: ["your must upload a photo"],
  },

  session: { currentUserId: 25 }

}