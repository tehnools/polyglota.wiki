# Designed Routes for API calls
These are examples that you should follow  
### prefix = "/api/v1"  

### know || toKnow eg. ["Mandarin", "Japanese"]  
  
## Login Routes 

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
### GET: .get("/users") (Authenticated)  
RESPONSE:  
  CODE: 200  
```
  [
  {
    id: 1,
    name: "",
    languages: {
      toKnow: [],
      know:  []
    },
 {
    id: 1,
    name: "",
    languages: {
      toKnow: [],
      know:  []
    },
  }
  ]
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
```
***


### POST: .post("/users")  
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
```
***