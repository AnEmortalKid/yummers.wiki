# GET associates/list

Returns a collection of all the [Associate](//github.com/AnEmortalKid/yummers/wiki/Associate) objects within the system

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/associates/list

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/associates/list"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 200 OK

## Sample Response
    [
      {
      "associateId":"1",
      "firstName":"1-fn",
      "lastName":"1-ln",
      "email":"1-fn.1-ln@domain.com"
      },
      {
      "associateId":"2",
      "firstName":"2-fn",
      "lastName":"2-ln",
      "email":"2-fn.2-ln@domain.com"
      }
    ]