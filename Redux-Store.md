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
    userId: 1, // Int
    name: "Rahul", // String
    email: "email@email.com", //String
    profileId: 99, 
    toKnow: [], // Object language
    know: [] // Object language
  },
  auth: "ASDFFAWEAFDSAFFFFFFFFFFFF", // BASE64 
  matches: [], // Object
  potentialMatches: [] // Object language
}
 
```

## Language DATA STRUCT
```
{
  id: 1, //int  
  userId: 1, // int foreign
  name: "Japanese", // name
  countryCode: "jp",  
  isKnown: false
}
```

## add profile
```
runs add profile function from api.js
