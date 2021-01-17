```js

{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'Eric O.',
        email: 'fireball1@gmail.com',
        birthday: 01-13-1990,
        gender: M
      },
      2: {
        id: 2,
        username: 'Felicia C.',
        email: 'imfaster@yahoo.com',
        birthday: 03-29-2000,
        gender: F
      },
      3: {
        id: 3,
        username: 'Gary P.',
        email: 'smoothsailing@gmail.com',
        birthday: 06-14-1986,
        gender: M
      }
    },

    routes: {
      1: {
        id: 1,
        routeName: 'Tour de New York',
        creatorId: 7,
        activity: 'cycling',
        location: 'New York City',
        distance: 50 mi,
        start_pos_lat: 40.7128,
        start_pos_long: 74.0060,
        end_pos_lat: 40.8249, 
        end_pos_long: 74.2109
      },
      2: {
        id: 2,
        routeName: 'Path of Moguls',
        creatorId: 5,
        activity: 'running',
        location: "Catskills, NY",
        distance: 15 mi,
        start_pos_lat: 42.0093, 
        start_pos_long: 74.3821,
        end_pos_lat: 42.8249, 
        end_pos_long: 74.2109
      }
      3: {
        id: 3,
        routeName: 'Boulevard of Dreams',
        creatorId: 6,
        activity: 'walking',
        location: "Miami, FL",
        distance: 20 mi,
        start_pos_lat: 25.7617,
        start_pos_long: 80.1918,
        end_pos_lat: 25.8249, 
        end_pos_long: 80.2109
      }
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
        userId: 1,
        friendId: 2
      }
      2: {
        id: 2,
        userId: 1,
        friendId: 3
      }
    },

    comments: {
      1: {
        id: 1,
        body: "Great job Eric! Keep it up!",
        commentableId: 1,
        commentableType: "Route",
        user_id: 4
      }
    },

    cheers: { (Bonus)
      1: {
        id: 1,
        cheerableId: 1,
        cheerableType: "Goal"
        user_id: 1
      }
    },

    goals: { (Bonus)
      1: {
        id: 1,
        title: "1st 5k",
        userId: 6,
        goalType: "Distance",
        goalNumber: 5
      }
    }

    errors: {
      login: ["Incorrect username or password"],
      commentForm: ["Cannot be blank"]
    }

    session: { currentUserId: 1}
  }
}

```