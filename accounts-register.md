# POST Register
Registers a new account with the service

**ROLE ACCESS LEVEL:** ROLE_ADMIN

## Resource URL
http://yummers-rest/accounts/register

## Resource Information Success
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/accounts/register"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 200 OK

## Resource Information Failure
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/accounts/register"
* **reason:** "Could not create account with username=<USERNAME>"
* **Content-Length:** 0
* **HTTP:** HTTP/1.1 418 I_AM_A_TEAPOT

## Sample Request
    {
     "username":"test",
     "password":"test",
     "accessLevel":"ROLE_ADMIN"
    }

## Sample Response
    true