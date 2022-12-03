```javascript 


{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Anthony",
        lastName: "Chiodi",
        email: "foodgoblin25@gmail.com",
        phoneNumber: "718-222-3675",
        reservations: [23, 4242, 534, 234],
        reviews: [12, 300, 13, 33],
        saves: [10, 123, 532, 2345]
      }
    },
    restaurants: {
      25: {
        id: 25,
        name: "Allred's Restaurant",
        address: "565 Mountain Village Blvd, Telluride Ski Resort Gondola Station 
        at San Sophia, Mountain Village, CO 81435",
        description: "Elegant rustic ambiance creates an unique dining experience 
        at 10,551 feet above sea level!",
        reservations: [200, 159, 324],
        reviews: [890, 33, 432, 643]
      }
    },
    reviews: {
      12: {
        id: 12,
        comment: "",
        overallRating: "5",
        foodRating: "5",
        serviceRating: "5",
        ambienceRating: "5",
        restaurantId: 10,
        userId: 1,
      }
    },
   reservations: {
      1: {
        id: 1,
        date: "21-10-2023T20:00",
        partySize: 8,
        restaurantId: 25,
        userId: 1,
      }
    },
    saves: {
        1: {
           id: 1,
           restaurantId: 10,
           userId: 1
        }
    }
  },
  ui: {
    modals:  Signin/Signup
  },
  errors: {
    login: ["Invalid Entry. Please try again."],
    signup: ["the following field(s) cannot be blank: ", "Account already exists with provided email/phone please try again" ],
    reviews: ["Comment section cannot be blank"]
  },
  session: { currentUserId: 1 }
}