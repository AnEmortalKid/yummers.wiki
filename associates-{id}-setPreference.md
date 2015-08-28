# POST associates/{id}/setPreference

Sets the desired preference from [FoodPreference](//github.com/AnEmortalKid/yummers/wiki/FoodPreference) for the associate with the given ID

**ROLE ACCESS LEVEL:** ROLE_ADMIN

## Resource URL
https://yummers-rest/associates/register

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/associates/{ID}/setPreference"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 200 OK

## Request Parameters
* **id:** _Required_ the identifier for the associate whos preference should be updated

## Sample Request
    {"foodPreference":"BREAKFAST"}


## Sample Response
    {
    "id":"55da633a349b2c6ad04a79c7",
    "associate":
      {
      "associateId":"TT002233",
      "firstName":"Testo",
      "lastName":"Testington",
      "email":"Testo.Testington@null"
      },
    "preferenceType":"BREAKFAST"
    }