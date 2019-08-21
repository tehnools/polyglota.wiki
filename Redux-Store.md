As agreed by group this will be the redux store
```
{
  info : { 
    pending: true, // default true
    error: {
      code: 404,
      message: ""},
    toastIsVisibile: false,
  },
  user: {
    id: 1, // Int
    name: "Rahul", // String
    email: "email@email.com", //String
    profileId: 99,
    languages: [],
    auth: "ASDFFAWEAFDSAFFFFFFFFFFFF", // BASE64 
  },
  matches: [], // Object
  potMatches: [] // Object language,
}
```

## UsersLanguages DATA STRUCT
```
{
  id: 1, //int  
  userId: 1,
  languageId: 1
}
```

## Language DATA STRUCT
```
{
  id: 1, //int  
  name: "Japanese", // name
  countryCode: "jp",  
}
```
## Profile DATA STRUCT
```
{
  id: 1, //int  
  userId: 1,
  name: "Terrible Learner"
  description: "blahblahblah"
}
```
