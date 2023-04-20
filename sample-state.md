# Sample State

``` js
{
  entities: {
    users: {
      14: {
       id: 14,
       username: "love_to_pin",       
      },
      36: {
       id: 36,
       username: "pin_tastic",
      }
    },
    pins: {
      1: {
       id: 1,
       title: "Beautiful Sunset in Bali",
       userId: 14,
      },
      2: {
       id: 2,
       title: "Delicious Homemade Dinners!",
       userId: 36,
      },
      3: {
       id: 3,
       title: "Cute Kitten",
       userId: 14,
       caption: "cute sleeping kitten",
      }
    },
    boards: {
      1: {
       id: 1,
       name: "Travel",
       userId: 14,
      },
     2: {
      id: 2,
      name: "Food",
      userId: 36,
     }
    },
    pin_boards: {
     1: {
      id: 1,
      pinId: 1,
      boardId: 1,
     },
     2: {
      id: 2,
      pinId: 2,
      boardId: 2,
     },
    follows: {
      1: {
           id: 1, 
           userIdFollower: 14,
           userIdFollowee: 36
        }
    }
  },
   ui: {
    loading: true/false,
    modal: true/false
   },
   errors: {
    login: ["Incorrect username/password combination"],
    pinForm: ["Pin title cannot be blank"],
    boardForm: ["Board title cannot be blank"]
   },
   session: { currentUserId: 14 }
}



```