# POST associates/register
Registers an Associate and stores it within the system, if an Associate already exists with the desired ID, an error (418) will be returned.

**ROLE ACCESS LEVEL:** ROLE_ADMIN

## Resource URL
https://yummers-rest/associates/register

## Resource Information Success
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/associates/register"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 201 Created

## Resource Information Failure
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/associates/register"
* **reason:** "Associate with the given id = {ID} already existed"
* **Content-Length:** 0
* **HTTP:** HTTP/1.1 418 I_AM_A_TEAPOT

## Sample Request
    {
    "associateId":"TT002233",
    "firstName":"Testo",
    "lastName":"Testington"
    }
## Sample Response
    {
    "associateId":"TT002233",
    "firstName":"Testo",
    "lastName":"Testington",
    "email":"Testo.Testington@domain.com"
    }
