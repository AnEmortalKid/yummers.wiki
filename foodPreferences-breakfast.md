# GET foodPreferences/breakfast

Returns a collection of all the [Associate](//github.com/AnEmortalKid/yummers/wiki/Associate) objects with the a [FoodPreference](//github.com/AnEmortalKid/yummers/wiki/FoodPreference) with BREAKFAST as its preference type.

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/foodPreferences/breakfast

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/foodPreferences/breakfast"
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