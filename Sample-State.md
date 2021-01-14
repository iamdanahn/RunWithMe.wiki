```js
{
  entities: {
    users: {
      5: {
        id: 5,
        username: 'Eric O.',
      },
      6: {
        id: 6,
        username: 'Felicia C.',
      },
      7: {
        id: 7,
        username: 'Gary P.',
      },
      allUsers: [5, 6, 7]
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
      },
      allRoutes: [1, 2, 3]
    },

    workouts: {
      1: {
        id: 1,
        user_id: 1,
        workout_name: "Why did I do this to myself...",
        route_id: 1,
        date: 01-13-2021,
        activity: "running",
        distance: 50,
        duration: 10:34:27,

      }
    },

    friending: {
      1: {
        id: 1,
        userId: 5,
        friendId: 6
      }
      2: {
        id: 2,
        userId: 5,
        friendId: 7
      }
      3: {
        id: 3,
        userId: 6,
        friendId: 5
      },
      4: {
        id: 4,
        userId: 7,
        friendId: 5
      }
    },

    comments: {
      1: {
        id: 1,
        body: "Great job Eric! Keep it up!",
        commentableId: 1
        commentableType: "Route"
      },
      allComments: [1]
    },

    cheers: { (Bonus)
      1: {
        id: 1,
        cheerableId: 1,
        cheerableType: "Goal"
      },
      allCheers: [1]
    },

    goals: { (Bonus)
      1: {
        id: 1,
        title: "1st 5k",
        userId: 6,
        goalType: "Distance",
        goalNumber: 5,
        complete: false
      },
      allGoals: [1]
    }

    errors: {
      login: ["Incorrect username or password"],
      commentForm: ["Cannot be blank"]
    }

    session: { currentUserId: 90}
  }
}
```