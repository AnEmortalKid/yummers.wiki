# GET rotations/current

Returns the most current [Rotation](//github.com/AnEmortalKid/yummers/wiki/Rotation) object. There will only be either a single one, or none. An empty response from this method indicates that there are no food events currently scheduled and no rotations active in the system.

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/rotations/current

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/rotations/current"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 200 OK

## Sample Response
    {
      "id" : "55da137c0237812e7d313b07",
      "breakfastAssociates" : [ "3", "4", "5", "6", "7", "8", "17", "1", "2", "3" ],
      "snackAssociates" : [ "11", "12", "13", "14", "15", "16", "18", "9", "10", "11" ],
      "nextBreakfastStarter" : "4",
      "nextSnackStarter" : "12",
      "active" : true
    }