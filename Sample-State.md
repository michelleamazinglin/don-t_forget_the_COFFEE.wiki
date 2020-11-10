```javascript
{
 entities: {
  users: {
   1: { 
       id: 1,
       first_name: "MiuMiu",
       last_name: "Lin",
       email: "miumiulin@gmail.com",
       username: "MiuMiu the best"
      }
  },
  lists: {
   1: {
       id: 1,
       title: "code"
      },
   2: {
       id: 2,
       title: "life"
      }
  },
  tasks: {
   1: {
       id: 1,
       list_id: 2,
       body: "play animal crossing",
       completed: false
      },
   2: {
       id: 2,
       list_id: 2,
       body: "shop on Anisy",
       completed: false
      },
   3: {
       id: 3,
       list_id: 2,
       body: "book AirBnB",
       completed: false
      },
   4: {
       id: 4,
       list_id: 1,
       body: "Full Stack Project - Don't forget the COFFEE",
       completed: false
      },
   5: {
       id: 5,
       list_id: 1,
       body: "graduate from App Academy",
       completed: false
      },
   6: {
       id: 6,
       list_id: 1,
       body: "pass all assessments",
       completed: true
      }
  }
 },
 ui: {
  loading: true/false
 },
 errors: {
  login: ["Wrong username/email/password"]
 },
 session: { currentUserId: 1 }
}

```