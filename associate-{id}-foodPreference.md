# GET associates/{id}/foodPreference
Finds the [FoodPreference](//github.com/AnEmortalKid/yummers/wiki/FoodPreference) for the Associate with the given id

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/associates/{id}/foodPreference


## Request Parameters
* **id:** _Required_ the identifier for the associate whos FoodPreference should be found

## Resource Information Success
* **Server:** Apache-Coyote/1.1
* **requestURL:** "/associates/{associateId}/foodPreference"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 201 Created

## Resource Information Failure
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/associates/{associateId}/foodPreference"
* **reason:** "Associate with id= {ID} did not exist in the system"
* **Content-Length:** 0
* **HTTP:** HTTP/1.1 418 I_AM_A_TEAPOT

## Sample Response
    {
    "id" : "55dfbc25349b6ce37ef77193",
    "associate" : {
    "associateId" : "TT002235",
    "firstName" : "Testo",
    "lastName" : "Testingtonlo",
    "email" : "Testo.Testingtonlo@null"
    },
    "preferenceType" : "BREAKFAST"
    }
