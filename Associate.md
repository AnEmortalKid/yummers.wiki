# Associate

An Associate represents a person that can participate in the food friday events.

## Field Guide
* **associateId:** a unique identifier for the Associate
 * _required for requests_
* **firstName:** the First Name for the Associate
 *  * _required for requests_
* **lastName:** the Last Name for the Associate
 *  * _required for requests_
* **email:** the Associate's email

## Creation
To create an associate, use the [[associates/register|associates-register]] API method.

## Deletion
To remove an associate, use the [[associates/{id}/unregister|associates-%7Bid%7D-unregister]] API method.

## Sample Request
    {
    "associateId":"TT002233",
    "firstName":"Testo",
    "lastName":"Testington"
    }

## Sample Reply
    {
    "associateId":"TT002233",
    "firstName":"Testo",
    "lastName":"Testington",
    "email":"Testo.Testington@domain.com"
    }