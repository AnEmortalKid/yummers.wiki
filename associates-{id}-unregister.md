# POST associates/{id}/unregister
Unregisters the associate with the given ID from the system, if the existing ID did not exist then error (418) will be returned.

**ROLE ACCESS LEVEL:** ROLE_ADMIN

## Resource URL
https://yummers-rest/associates/{id}/unregister


## Request Parameters
* **id:** _Required_ the identifier for the associate to be unregistered

## Resource Information Success
* **Server:** Apache-Coyote/1.1
* **requestURL:** "/associates/{associateId}/unregister"
* **requestURL:** "/associates/register"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 201 Created

## Resource Information Failure
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/associates/{associateId}/unregister"
* **reason:** "No associate with given id= {ID} existed to be unregistered"
* **Content-Length:** 0
* **HTTP:** HTTP/1.1 418 I_AM_A_TEAPOT

## Sample Response
    true
