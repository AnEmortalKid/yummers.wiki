# POST associates/registerMultiple

Registers a list of Associates within the system. If any of the id's for the associates already mapped to a previous Associate, only those Associates which didn't exist will be created and returned in the response.

**Requires Authentication:** NO

## Resource URl
https://yummers-rest/associates/registerMultiple

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/associates/registerMultiple"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 201 CREATED

## Sample Request
    [
    	{
     	"associateId":"TS001133",
     	"firstName":"Testingon",
     	"lastName":"Samplex"
     	},
    
     	{
     	"associateId":"ST221133",
     	"firstName":"Samplingo",
     	"lastName":"Testendo"
     	}
    ]

## Sample Reply
	[
		{
		"associateId":"TS001133",
		"firstName":"Testingon",
		"lastName":"Samplex",
		"email":"Testingon.Samplex@domain.com"
		},
		{
		"associateId":"ST221133",
		"firstName":"Samplingo",
		"lastName":"Testendo",
		"email":"Samplingo.Testendo@domain.com"
		}
	]