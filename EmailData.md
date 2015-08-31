# EmailData
EmailData represents the bare minimum pieces of data needed to send an Email through the intertubes

## Field Guide
* **recipients:** a list of recipient emails to which the email data should be sent
 * _required for requests_
* **subject:** the subject of the email
 *  * _required for requests_
* **content:** the content of the email
 *  * _required for requests_

### Sample JSON
    {
        "recipients" : ["testEmail@someDomain.com"],
        "subject":"Test subject",
        "content": "this is the content of my email"
    }
