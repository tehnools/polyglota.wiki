# Designed Routes for API calls
These are examples that you should follow  
### prefix = "/api/v1"  

### skill in lanuage eg. ["novice", "expert" ....]  
  
## Login Routes 

### ("/logout") Client Side
Just delete the jwt token

### POST: .post("/login")  
BODY:
```
 {
    email: "",
    password: ""
  }
```
RESPONSE:  
  CODE: 200
```
  {
   auth: "ASDFASDFASDFASFDASFASFASDFAS"
  }
```
FAIL RESPONSE:  
  CODE: 400
```
  {
   code: 400, message: "Username or Password is Incorrect"
  }
```
***
## User Routes 
### GET: .get("/users/:id/pot") (Authenticated)  
```
getPotentialMatches(userId,languages){
  forEachlanguages  
  add a where clause for each language  
  select everything except email and password
  returns arrayOfUsers
}
```

RESPONSE:  
  CODE: 200  
```
  [
  {
    id: 1,
    name: "",
    languages: {
      toKnow: [],
      know:  [],
    learnerRating: 4 ,
    teacherRating: 4
    },
 {
    id: 1,
    name: "",
    languages: {
      toKnow: [],
      know:  []
    },
    learnerRating: 4 ,
    teacherRating: 4
  }
  ]
```
***
### GET: .get("/users/:id/matches") (Authenticated)  
To get matched users
```
getMatches(id){
for each matches
where user.id matches user.Id
join(users, matched)
  returns arrayOfUsers
}
DB: //todo
```
***

### GET: .get("/users/:id") (Authenticated)  
RESPONSE:  
  CODE: 200
```
  {
    id: 1,
    name: "",
    email: "",  // Make sure there is a join from profiles to users table
    languages: {
      toKnow: [],
      know:  []
  }
DB:
db.getUser() => db.getProfile() => db.getLanguages()
```
***

### POST: .post("/users")  
REQUEST:
redux user object

RESPONSE:  
  CODE: 201
```
  {
    id: 1,
    name: "",
    languages: {
      toKnow: [],
      know:  []
  }

DB:
db.addUser(user) => db.addProfile(user) => db.addLanguages(user)
```
***

### POST: .put("/users/:id")  
REQUEST:
redux user object (req.body)
userId (req.params.id)

RESPONSE:  
  CODE: 201
```
  {
    id: 1,
    name: "",
    languages: {
      toKnow: [],
      know:  []
  }
DB:
db.updateUser(user) => db.updateProfile(user) => db.addLanguages(user)
```
***
