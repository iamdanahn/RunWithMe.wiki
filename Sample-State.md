```js
{
  entities: {
    users: {
      5: {
        id: 5,
        username: 'Eric O.'
      },
      6: {
        id: 6,
        username: 'Felicia C.'
      },
      7: {
        id: 7,
        username: 'Gary P.'
      }
    },

    routes: {
      1: {
        id: 1,
        routeName: 'Tour de New York',
        creatorId: 7,
        location: 'New York City',
        distance: 50 mi,
        startPos: [40.7128, 74.0060],
        endPos: [40.8249, 74.2109]
      },
      2: {
        id: 2,
        routeName: 'Path of Moguls',
        creatorId: 5,
        location: "Catskills, NY",
        distance: 15 mi,
        startPos: [42.0093, 74.3821],
        endPos: [42.8249, 74.2109]
      }
      3: {
        id: 3,
        routeName: 'Boulevard of Dreams',
        creatorId: 6,
        location: "Miami, FL",
        distance: 20 mi,
        startPos: [25.7617, 80.1918],
        endPos: [25.8249, 80.2109]
      }
    },

    friending: {
      1: {
        id: 1,
        userId: 5,
        friendsId: 6, 7
      }
      2: {
        id: 2,
        userId: 6,
        friendsId: 5
      }
    },

    comments: {
      1: {
        id: 1,
        body: "Great job Eric! Keep it up!",
        authorId: 7
      }
    },

    cheers: { (Bonus)
      1: {
        id: 1,
        routeId: 1,
        userId: 5
      }
    },

    goals: { (Bonus)
      1: {
        id: 1,
        title: "1st 5k",
        userId: 6,
        goalType: "Distance",
        goalNumber: 5,
        complete: false
      }
    }

    errors: {
      login: ["Incorrect username or password"],
      commentForm: ["Cannot be blank"]
    }

    session: { currentUserId: 90}
  }
}
```