# CalendarInviteData
A CalendarInviteData specifies the recipients of a calendar invite event as well as the data for the event

## Field Guide

* **recipients:** a list of recipient emails to which the calendar invite data should be sent
 * _required for requests_
* **subject:** the subject of the calendar invite
 * _required for requests_
* **eventData:** an EventData object which contains the details for the Calendar Invite
 * _required for requests_

### Sample JSON
    {
        "recipientEmails" : ["testEmail@someDomain.com"],
        "subject":"This is a test meeting",
        "eventData": {
            "mailTo":"postman@yummers-rest.com",
            "dateStart":"2015-08-30T18:30:00.000-05:00",
            "dateEnd":"2015-08-30T19:30:00.000-05:00",
            "location":"Your desk",
            "description":"This is the meeting description",
            "summary":"A test summary"
        }
    }


## EventData
The EventData specifies the information for the invite including the location and times of the calendar invite.

## FieldGuide
* **mailTo:** the address to which one should direct inquiries regarding this calendar invite
 * _required for requests_
* **dateStart:** the starting date for the invite
 * _required for requests_
 * **format:** "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
  * _sample_    `"dateStart":"2015-08-30T18:30:00.000-05:00"`
* **dateEnd:** the ending date for the invite
 * _required for requests_
 * **format:** "yyyy-MM-dd'T'HH:mm:ss.SSSZZ"
  * _sample_    `"dateEnd":"2015-08-30T19:30:00.000-05:00"`
* **location:** the place in which the meeting will happen
 * _required for requests_
* **description:** the description of the invite
 * _required for requests_
* **summary:** a short summary for the invite
 * _required for requests_

### Sample JSON
    "eventData": {
        "mailTo":"postman@yummers-rest.com",
        "dateStart":"2015-08-30T18:30:00.000-05:00",
        "dateEnd":"2015-08-30T19:30:00.000-05:00",
        "location":"Your desk",
        "description":"This is the meeting description",
        "summary":"A test summary"
    }
