# GET foodEvents/listActive

Returns a collection of all the active [FoodEvent](//github.com/AnEmortalKid/yummers/wiki/FoodEvent) objects that have been created. The list of active events will include the most recent one, found by foodEvents/upcoming

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/rotations/past

## Resource Information
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/foodEvents/listActive"
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 200 OK

## Sample Response
    [ {
      "id" : "55e8fc010237a355e6e84c5a",
      "breakfastParticipants" : [ "3", "4" ],
      "snackParticipants" : [ "11", "12" ],
      "slot" : {
        "id" : "55e8fc010237a355e6e84c55",
        "slotDate" : {
          "year" : 2015,
          "dayOfMonth" : 11,
          "dayOfWeek" : 5,
          "era" : 1,
          "dayOfYear" : 254,
          "chronology" : {
            "zone" : {
              "fixed" : true,
              "id" : "UTC"
            }
          },
          "weekOfWeekyear" : 37,
          "monthOfYear" : 9,
          "weekyear" : 2015,
          "yearOfEra" : 2015,
          "yearOfCentury" : 15,
          "centuryOfEra" : 20,
          "fields" : [ {
            "lenient" : false,
            "rangeDurationField" : null,
            "leapDurationField" : {
              "unitMillis" : 86400000,
              "precise" : true,
              "name" : "days",
              "type" : {
                "name" : "days"
              },
              "supported" : true
            },
            "minimumValue" : -292275054,
            "maximumValue" : 292278993,
            "durationField" : {
              "unitMillis" : 31556952000,
              "precise" : false,
              "name" : "years",
              "type" : {
                "name" : "years"
              },
              "supported" : true
            },
            "name" : "year",
            "type" : {
              "rangeDurationType" : null,
              "durationType" : {
                "name" : "years"
              },
              "name" : "year"
            },
            "supported" : true
          }, {
            "lenient" : false,
            "rangeDurationField" : {
              "unitMillis" : 31556952000,
              "precise" : false,
              "name" : "years",
              "type" : {
                "name" : "years"
              },
              "supported" : true
            },
            "leapDurationField" : {
              "unitMillis" : 86400000,
              "precise" : true,
              "name" : "days",
              "type" : {
                "name" : "days"
              },
              "supported" : true
            },
            "minimumValue" : 1,
            "maximumValue" : 12,
            "durationField" : {
              "unitMillis" : 2629746000,
              "precise" : false,
              "name" : "months",
              "type" : {
                "name" : "months"
              },
              "supported" : true
            },
            "name" : "monthOfYear",
            "type" : {
              "rangeDurationType" : {
                "name" : "years"
              },
              "durationType" : {
                "name" : "months"
              },
              "name" : "monthOfYear"
            },
            "supported" : true
          }, {
            "rangeDurationField" : {
              "unitMillis" : 2629746000,
              "precise" : false,
              "name" : "months",
              "type" : {
                "name" : "months"
              },
              "supported" : true
            },
            "minimumValue" : 1,
            "maximumValue" : 31,
            "lenient" : false,
            "unitMillis" : 86400000,
            "durationField" : {
              "unitMillis" : 86400000,
              "precise" : true,
              "name" : "days",
              "type" : {
                "name" : "days"
              },
              "supported" : true
            },
            "name" : "dayOfMonth",
            "type" : {
              "rangeDurationType" : {
                "name" : "months"
              },
              "durationType" : {
                "name" : "days"
              },
              "name" : "dayOfMonth"
            },
            "supported" : true,
            "leapDurationField" : null
          } ],
          "values" : [ 2015, 9, 11 ],
          "fieldTypes" : [ {
            "rangeDurationType" : null,
            "durationType" : {
              "name" : "years"
            },
            "name" : "year"
          }, {
            "rangeDurationType" : {
              "name" : "years"
            },
            "durationType" : {
              "name" : "months"
            },
            "name" : "monthOfYear"
          }, {
            "rangeDurationType" : {
              "name" : "months"
            },
            "durationType" : {
              "name" : "days"
            },
            "name" : "dayOfMonth"
          } ]
        },
        "schedulable" : false
      },
      "calendarInviteSent" : false,
      "reminderSent" : false,
      "active" : true
    }]