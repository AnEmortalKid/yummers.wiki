# POST checkDate
Checks whether a given date in the form "dd/MM/YYYY" is banned or not

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/bannedDates/checkDate

## Resource Information Success
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/bannedDates/checkDate
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 201 Created

## Sample Request
"25/09/2017"

## Sample Response
    true