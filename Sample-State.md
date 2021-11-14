```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "aji@aji.com",
        fname: "Aji",
        lname: "Ruyi"
      },

      2: {
        id: 2,
        email: "lucki@lucki.com",
        fname: "Lucki",
        lname: "Ruyi"
      }
    },

    restaurants: {
      1: {
        id: 1,
        name: "Meizhou Dongpo Restaurant",
        description: "Storied Sichuanese cuisine and authentic Meizhou innovations",
        category: "Chinese",
        address: "10250 Santa Monica Blvd. Suite 200A Suite 200A Los Angeles, CA 90067",
        location: "Los Angeles",
      },

      2: {
        id: 2,
        name: "Terra",
        description: "Rooftop restaurant featuring a wood-burning Italian grill",
        category: "Italian",
        address: "10250 Santa Monica Blvd Los Angeles, CA 90067",
        location: "Los Angeles",
      },
    },

    reservations: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 1,
        date: "12/2/2021,
        time: "7:00pm",
        partySize: 6
      },

      2: {
        id: 2,
        userId: 2,
        restaurantId: 2,
        date: "12/25/2021,
        time: "6:00pm",
        partySize: 4
      },
    },

    reviews: {
      1: {
        id: 1,
        title: "Authentic Chinese food"
        rating: 5,
        content: "I am a regular and I love the food. This place is also dog-friendly"
        authorId: 1,
        restaurantId: 1,
        reviewDate: "08/18/2021"
      },

      2: {
        id: 2,
        title: "Great view"
        rating: 5,
        content: "Fabulous outdoor dining area. Had an amazing time!"
        authorId: 2,
        restaurantId: 2,
        reviewDate: "07/28/2021"
      },

    favorites: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 1,
      },

      2: {
        id: 2,
        userId: 1,
        restaurantId: 2,
      },

      3: {
        id: 3,
        userId: 2,
        restaurantId: 2,
      },
    },
  },

  ui: {
    loading: true/false,
    modal: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    signUp: ["Username or password cannot be blank"]
  },

  session: { currentUserId: 1 }

}
```