# GET foodPreferences/missing

Returns a collection of all the [Associate](//github.com/AnEmortalKid/yummers/wiki/Associate) objects that do not have a FoodPreference associated to them.

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/foodPreferences/missing

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/foodPreferences/missing"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 302 FOUND

## Sample Response
	[ 
	{
	  "associateId" : "TT001122",
		"firstName" : "Testington",
		"lastName" : "Testpor",
		"email" : "Testington.Testpor@someDomain.com"
	}, {
	  "associateId" : "SU002211",
		"firstName" : "Samplingo",
		"lastName" : "Usendo",
		"email" : "Sampling.Usendo@someDomain.com"
	}, 
	]

## Sample Response (Non Missing)
    []