# POST banDate
Bans a given date "dd/MM/YYYY" and ensures that new rotations will not consider this date as available for schedule

**ROLE ACCESS LEVEL:** ROLE_ADMIN

## Resource URL
https://yummers-rest/bannedDates/banDate

## Resource Information Success
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/bannedDates/banDate
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 201 Created

## Sample Request
"25/09/2017"

## Sample Response
        {
      "id" : "55eb164b349b0b9c24954241",
      "bannedDate" : {
        "dayOfMonth" : 5,
        "dayOfWeek" : 6,
        "era" : 1,
        "year" : 2015,
        "dayOfYear" : 248,
        "chronology" : {
          "zone" : {
            "fixed" : true,
            "id" : "UTC"
          }
        },
        "monthOfYear" : 9,
        "weekOfWeekyear" : 36,
        "weekyear" : 2015,
        "yearOfEra" : 2015,
        "yearOfCentury" : 15,
        "centuryOfEra" : 20,
        "fields" : [
          {
            "lenient" : false,
            "minimumValue" : -292275054,
            "maximumValue" : 292278993,
            "rangeDurationField" : null,
            "leapDurationField" : {
              "precise" : true,
              "unitMillis" : 86400000,
              "name" : "days",
              "type" : {
                "name" : "days"
              },
              "supported" : true
            },
            "durationField" : {
              "precise" : false,
              "unitMillis" : 31556952000,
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
          },
          {
            "lenient" : false,
            "minimumValue" : 1,
            "maximumValue" : 12,
            "rangeDurationField" : {
              "precise" : false,
              "unitMillis" : 31556952000,
              "name" : "years",
              "type" : {
                "name" : "years"
              },
              "supported" : true
            },
            "leapDurationField" : {
              "precise" : true,
              "unitMillis" : 86400000,
              "name" : "days",
              "type" : {
                "name" : "days"
              },
              "supported" : true
            },
            "durationField" : {
              "precise" : false,
              "unitMillis" : 2629746000,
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
          },
          {
            "minimumValue" : 1,
            "maximumValue" : 31,
            "rangeDurationField" : {
              "precise" : false,
              "unitMillis" : 2629746000,
              "name" : "months",
              "type" : {
                "name" : "months"
              },
              "supported" : true
            },
            "lenient" : false,
            "durationField" : {
              "precise" : true,
              "unitMillis" : 86400000,
              "name" : "days",
              "type" : {
                "name" : "days"
              },
              "supported" : true
            },
            "unitMillis" : 86400000,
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
          }
        ],
        "values" : [
          2015,
          9,
          5
        ],
        "fieldTypes" : [
          {
            "rangeDurationType" : null,
            "durationType" : {
              "name" : "years"
            },
            "name" : "year"
          },
          {
            "rangeDurationType" : {
              "name" : "years"
            },
            "durationType" : {
              "name" : "months"
            },
            "name" : "monthOfYear"
          },
          {
            "rangeDurationType" : {
              "name" : "months"
            },
            "durationType" : {
              "name" : "days"
            },
            "name" : "dayOfMonth"
          }
        ]
      },
      "year" : 2015,
      "month" : 9,
      "day" : 5
    }