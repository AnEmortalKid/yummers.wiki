# POST postman/sendEmail

Sends a [EmailData](//github.com/AnEmortalKid/yummers/wiki/EmailData) through the intertubes

**ROLE ACCESS LEVEL:** ROLE_SUPER

## Resource URL
https://yummers-rest/postman/sendEmail

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/postman/sendEmail"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 200 OK

## Sample Request
	{
		"recipients" : ["testEmail@someDomain.com"],
		"subject":"Test subject",
		"content": "this is the content of my email"
	}

## Sample Response
    true