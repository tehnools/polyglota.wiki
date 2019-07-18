As agreed by group this will be the redux store
```
{
  info : { 
    pending: false,   
    error: {
      code: 404,
      message: ""}    
  },
  user: {
    id: 1, // Int
    name: "Rahul", // String
    email: "email@email.com", //String
    profileId: 99, 
    languages: {
      toKnow: [], // Object language
      know: [] // Object language
    }
  },
  auth: "ASDFFAWEAFDSAFFFFFFFFFFFF", // BASE64 
  matches: [], // Object
  potentialMatches: [] // Object language
}
 
```

## User DATA struct
```
{
  id: 1, //int  
  email: "test@test.com", //string
  password: "" //string //unique (hashed)  
}
```

## Profile DATA struct
```
{
  id: 1, //int  
  userId: 1, // int foreign
  name: "test@test.com", //string
  password: "" //string //unique (hashed)  
}
```

## Language DATA STRUCT
```
{
  id: 1, //int  
  userId: 1, // int foreign
  name: "Japanese", // name
  isKnown: false
}
```