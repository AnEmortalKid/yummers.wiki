# GET list
Returns the list of dates that have been banned

**ROLE ACCESS LEVEL:** ROLE_BASIC

## Resource URL
https://yummers-rest/bannedDates/list

## Resource Information Success
* **Server:** Apache-Coyote/1.1
* **X-Application-Context:** application
* **requestURL:** "/bannedDates/list
* **Response Formats:** JSON
* **HTTP:** HTTP/1.1 201 Created

## Sample Response
        [
      {
        "id" : "55eb1171349b535cc66d9615",
        "bannedDate" : {
          "dayOfMonth" : 18,
          "dayOfWeek" : 5,
          "era" : 1,
          "year" : 2015,
          "dayOfYear" : 261,
          "chronology" : {
            "zone" : {
              "fixed" : true,
              "id" : "UTC"
            }
          },
          "monthOfYear" : 9,
          "weekOfWeekyear" : 38,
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
            18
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
        "day" : 18
      },
      {
        "id" : "55eb1171349b535cc66d9616",
        "bannedDate" : {
          "dayOfMonth" : 24,
          "dayOfWeek" : 4,
          "era" : 1,
          "year" : 2015,
          "dayOfYear" : 358,
          "chronology" : {
            "zone" : {
              "fixed" : true,
              "id" : "UTC"
            }
          },
          "monthOfYear" : 12,
          "weekOfWeekyear" : 52,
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
            12,
            24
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
        "month" : 12,
        "day" : 24
      }
      ]