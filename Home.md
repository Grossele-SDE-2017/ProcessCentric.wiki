# ProcessCentric Service Wiki!
## User

##### newUser (/user/new )
> **HTTP REQUEST** : POST

Generate a new user and persist it into the DB. 
It is a POST request, that accept a JSON that describes the user. 

If the process is sucessfull, return the following JSON

```json
{
"success":"True"
}
```
otherwise return 
```json
{
"success":"False"
}
```

***
##### existUser (/user/exist/{id})
> **HTTP REQUEST** : GET
   
It is a simple GET request that have for parameter the id of the user. It checks if the user exist into the DB, if yes return a JSON like the following:
```json
{
"success":"True"
}
```
Otherwise return
```json
{
"success":"False"
}
```

***
##### getProfile (/user/profile/{id}
> **HTTP REQUEST** : GET

It is a GET request that take in input the id of the user, and return his actual profile. 


## Suggestion
##### newSuggestion (/suggestion/new/{uid}/{oldTitle})
> **HTTP REQUEST** : POST

This is a POST request that takes in input two parameters that are the user id and the old title (must be empty if we want to create a new suggestion). In addition it takes in input a JSON who describes the the suggestion that we want to insert. 


##### deleteSuggestion (/suggestion/delete/{uid}/{title})
> **HTTP REQUEST** : GET

It is a simple GET request that have for parameter the id of the user and the title of the suggestion that we want to delete. If the call has success, it return a JSON like the following:
```json
{
"success":"True"
}
```
Otherwise return
```json
{
"success":"False"
}
```

##### showsuggestionss (/suggestion/show/{id})
> **HTTP REQUEST** : GET

It is a GET request whith one parameter that is the id of the user. This call return all the suggestions that the user has setted.


## Place
##### showByType (/place/show/{id}/{type})
> **HTTP REQUEST** : GET

It is a GET request with two parameters, the user id and the type. It shows all the places of a given type of the user which the parameter id. The result is a JSON containing different places 
If something wrong happen, the call return a bad HTTP status.

##### newPlace(/place/new)
> **HTTP REQUEST** : POST

This is a POST request. It adds a place of a type defined in an input JSON 
If something go wrong it returns a bad HTTP status.

##### deleteSuggestion (/place/delete/{id}/{type})
> **HTTP REQUEST** : GET

It is a request with two parameters, the user id and the type. It deletes all the places of a given type of the user which the parameter id. 
