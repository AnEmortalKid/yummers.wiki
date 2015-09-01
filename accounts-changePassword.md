# POST Change Password
Changes the password for the given user. The user that calls this method must be the authenticated user. An error will be returned if the old password was invalid, the user that requested the password change was not the same user as the one sent in the request

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
http://yummers-rest/accounts/changePassword

## Resource Information Success
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/accounts/changePassword"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 200 OK

## Resource Information Failure
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/accounts/changePassword"
* **reason:** "Could not change password."
* **Content-Length:** 0
* **HTTP:** HTTP/1.1 418 I_AM_A_TEAPOT

## Sample Request
    {
     "username":"guest",
     "oldPassword":"guest1",
     "newPassword":"guest"
    }

## Sample Response
    true