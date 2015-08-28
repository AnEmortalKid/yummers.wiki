# POST associates/registerWithPreference

Registers an Associate with a FoodPreference within the system. If an Associate already exists with a preference, then an error (418) will be returned.

**ROLE ACCESS LEVEL:** ROLE_ADMIN

## Resource URL
https://yummers-rest/associates/registerWithPreference

## Resource Information Success
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/associates/registerWithPreference"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 201 Created

## Resource Information Failure
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/associates/registerWithPreference"
* **reason:** "Associate with given id = TT002233 already existed. Did you mean to use /{associateId}/setPreference ?"
* **Content-Length:** 0
* **HTTP:** HTTP/1.1 418 I_AM_A_TEAPOT


## Sample Request
    { 
    "associateId":"TT002233",
    "firstName":"Testo",
    "lastName":"Testington",
    "foodPreference":"snack"
    }

## Sample Response
    {
    "id":"55da633a349b2c6ad04a79c7","associate":
     {
     "associateId":"TT002233",
     "firstName":"Testo",
     "lastName":"Testington",
     "email":"Testo.Testington@null"
     },
    "preferenceType":"SNACK"
    }