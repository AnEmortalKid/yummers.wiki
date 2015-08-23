# GET associates/list

Returns a collection of all the [Associate](//github.com/AnEmortalKid/yummers/wiki/Associate) objects within the system

## Resource URL

https://yummers-rest/associates/list

## Resource Information

* **Response Formats:** JSON
* **HTTP Headers:** "resourceURL" = "/associates/list"
* **HTTP Status Code: ** 200 - OK

## Sample Response
> [{"associateId":"1","firstName":"1-fn","lastName":"1-ln","email":"1-fn.1-ln@domain.com"},{"associateId":"2","firstName":"2-fn","lastName":"2-ln","email":"2-fn.2-ln@domain.com"}]

# GET associates/preferences

Returns a collection of all the [FoodPreference]()

## Resouce URL
https://yummers-rest/associates/preferences

* **Response Formats:** JSON
* **HTTP Headers:** "resourceURL" = "/associates/preferences"
* **HTTP Status Code: ** 200 - OK

## Sample Response
> [{"id":"55d96ff7349bf1b43d49fa55","associate":{"associateId":"1","firstName":"1-fn","lastName":"1-ln","email":"1-fn.1-ln@null"},"preferenceType":"BREAKFAST"}]
