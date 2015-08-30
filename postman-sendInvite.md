# POST postman/sendInvite

Sends a [CalendarInviteData](//github.com/AnEmortalKid/yummers/wiki/CalendarInviteData) through the intertubes

**ROLE ACCESS LEVEL:** ROLE_SUPER

## Resource URL
https://yummers-rest/postman/sendInvite

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/postman/sendInvite"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 200 OK

## Sample Request
	{
		"recipientEmails" : ["testReceive1@someEmail.com", "testReceive2@someEmail.com"],
		"subject":"This is the subject of the meeting",
		"eventData": {
				"mailTo":"postman@yummers-rest.com",
				"dateStart":"2015-08-30T18:30:00.000-05:00",
				"dateEnd":"2015-08-30T19:30:00.000-05:00",
				"location":"In space",
				"description":"We are wizards so we shall do this in space",
				"summary":"Email summary"
		}
	}


## Sample Response
    true