# GET foodPreferences/list

Returns a collection of all the [FoodPreference](//github.com/AnEmortalKid/yummers/wiki/FoodPreference) objects within the system. This, in conjunction with [[foodPreferences-missing]] will return the list of all Associates, some with preference and some without it.

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/foodPreferences/list

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/foodPreferences/list"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 302 FOUND

## Sample Response
    [
      {
      "id" : "55da11ae0237812e7d313ab1",
      "associate" : {
        "associateId" : "TT001122",
        "firstName" : "Testington",
        "lastName" : "Testpor",
        "email" : "Testington.Testpor@someDomain.com"
      },
      "preferenceType" : "BREAKFAST"
     }, 
     {
      "id" : "55da11ae0237812e7d313ab2",
      "associate" : {
        "associateId" : "SU002211",
        "firstName" : "Samplingo",
        "lastName" : "Usendo",
        "email" : "Sampling.Usendo@someDomain.com"
      },
      "preferenceType" : "SNACK"
     } 
    ]