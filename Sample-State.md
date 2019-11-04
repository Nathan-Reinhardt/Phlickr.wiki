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
    albums: {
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
    },
    photos: {
      1: {
        id: 1,
        title: "Aloha",    
        author_id: 3,
        album_id: 1,
        views: 10,
        faves_num: 4,
        description: "Sun shines bright on the warm waters"
      },
      2: {
        id: 2,
        title: "Soothing Market",    
        author_id: 1,
        album_id: 2,
        views: 25,
        faves_num: 8,
        description: "Market place is booming with lots of people"
      },
      2: {
        id: 3,
        title: "Camping Yellowstone",    
        author_id: 2,
        album_id: null,
        views: 42,
        faves_num: 20,
        description: "Giant rocks look super detailed from nature"
      }
    },
    faves: {
      1: {
        id: 1, 
        user_id: 2, 
        photo_id: 2
      },
      2: {
        id: 2,
        user_id: 3    
        photo_id: 3
      },
      3: {
        id: 3, 
        user_id: 1,    
        photo_id: 1
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: 2,    
        photo_id: 3,
        body: "I love the atmosphere in this picture"
      },
      2: {
        id: 2,
        user_id: 1,    
        photo_id: 2,
        body: "Look how happy they all are!"
      },
      3: {
        id: 3,
        user_id: 3,    
        photo_id: 1,
        body: "I wanna go there now :)"
      }
    },
    tags: {
      1: {
        id: 1,    
        photo_id: 3,
        tags: ["camping", "nature"]
      },
      2: {
        id: 2,    
        photo_id: 1,
        tags: ["beach", "ocean", "sun"]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    albumForm: ["Title can't be blank"],
    photoForm: ["Title can't be blank"],
    commentForm: ["Body can't be blank"]
  },
  session: { currentUserId: 15 }
}