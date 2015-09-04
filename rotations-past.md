# GET rotations/past

Returns a collection of all the past [Rotation](//github.com/AnEmortalKid/yummers/wiki/Rotation) objects that have been created.

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/rotations/past

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/rotations/past"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 200 OK

## Sample Response
	    [
	 {
      "id" : "55da11ae0237812e7d313ac1",
      "breakfastAssociates" : [ "1", "2", "3", "4", "5", "6", "7", "8" ],
      "snackAssociates" : [ "9", "10", "11", "12", "13", "14", "15", "16" ],
      "nextBreakfastStarter" : "2",
      "nextSnackStarter" : "10",
      "active" : false
    }, {
      "id" : "55da11f40237812e7d313acb",
      "breakfastAssociates" : [ "2", "3", "4", "5", "6", "7", "8", "1" ],
      "snackAssociates" : [ "10", "11", "12", "13", "14", "15", "16", "9" ],
      "nextBreakfastStarter" : "3",
      "nextSnackStarter" : "11",
      "active" : false
    }
    ]