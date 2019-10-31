```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: "Nathan",
        last_name: "Reinhardt",
        email: "nreinhardt7891@gmail.com",
        age: 22
      },
      2: {
        id: 2,
        first_name: "Shaggy",
        last_name: "Myers",
        email: "SMyers@hotmail.com",
        age: 31
      },
      3: {
        id: 3,
        first_name: "Carly",
        last_name: "Shannon",
        email: "CarlyS@yahoo.com",
        age: 25
      },
    },
    album: {
      1: {
        id: 1,
        title: "Hawaii",
        description: "I love these photos from the islands",    
        user_id: 3    
      },
      2: {
        id: 2,
        title: "Britain",
        description: "The great country of Britain",    
        user_id: 1    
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
  session: { currentUserId: 25 }
}