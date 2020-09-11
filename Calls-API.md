The Calls API provides access to TeamHaven's Call Management functionality. To access the answers from completed Calls, use the [Answers API](Answers-API).

1. [Get a Call](#get-call)
1. [Create a Call](#create-a-call)
1. [Update a Call](#update-an-existing-call)
1. [Delete a Call](#delete-a-call)
1. [Assign a Call to a User](#assign-a-call-to-a-user)
1. [Remove a Call assignment](#remove-a-call-assignment)
1. [Get the User assigned to a Call](#get-the-user-assigned-to-a-call) 
1. [Get a Call's Questionnaire](#get-calls-questionnaire)
1. [Get a Call's Questionnaire Manifest](#get-calls-questionnaire-manifest)
1. [Activate a Call](#activate-a-call)
1. [Deactivate a Call](#deactivate-a-call)
1. [Withdraw a Call](#withdraw-a-call)

### Get Call

    GET /api/calls/:id[?schema=true]

Retrieves the Call with the specified Call ID. If `schema=true`, then the Call's Attribute Schema is included in the response.

#### Response body

```javascript
{
  "CallID": 1,
  "ProjectID": 1,
  "TargetID": 1,
  "UserID": 3,
  "QuestionnaireID": 1,
  "EarliestDate": "2016-11-16T00:00:00",
  "LatestDate": "2016-11-22T00:00:00",
  "Status": 3,
  "ActualStart": "2016-11-16T09:00:00",
  "Attributes": {
    "Wave": "Wave 01"
  }
}
```

### Create a Call

    POST /api/projects/:pid/targets/:tid/calls

Creates a new Call in the Project specified by `:pid` visiting the Target specified by `:tid`. TeamHaven supports two types of Call, normal and Fixed Appointments. Both types of Call can be created by varying the request's JSON payload.

To create a normal Call:

```javascript
{
  EarliestDate: "2015-12-13T00:00:00", // Times have no meaning for EarliestDate or
  LatestDate: "2015-12-19T00:00:00"    // LatestDate and will be ignored
}
```
To create a Fixed Appointment:

```javascript
{
  FixedAppointment: true,
  PlannedStart: "2015-12-13T15:00:00",  // The date and time of the appointment
  PlannnedDuration: 60                  // The expected duration of the appointment, in minutes (optional)
}
```

If the Project has a Call Schema, then a set of Call Attributes can be included:

```javascript
{
  EarliestDate: "2015-12-13T00:00:00", // Times have no meaning for EarliestDate or
  LatestDate: "2015-12-19T00:00:00",   // LatestDate and will be ignored
  PlannedDuration: 45,                 // The expected duration of the Call, in minutes (optional)
  Attributes: {
    AttributeName1: "Attribute Value 1",
    AttributeName2: "Attribute Value 2"
  }
}
```

By default, new Calls will use the Project's latest active Questionnaire, but you can also assign it a specific Questionnaire using the `QuestionnaireID` property

```javascript
{
  QuestionnaireID: 42, // The Questionnaire must belong to the Project you are creating the Call in
  EarliestDate: "2015-12-13T00:00:00",
  LatestDate: "2015-12-19T00:00:00"
}
```

### Update an existing Call

    PUT /api/calls/:id

Updates an existing Call. This can be used to change basic information about Calls which have not yet been completed. The request payload uses the same structure as creating a Call. Not all properties must be specified, those that are omitted will be left untouched on the server.

_Note: It is currently possible to alter the dates and attributes of completed Calls, but this is likely to change without warning, so do not rely on it!_

### Delete a Call

    DELETE /api/calls/:id

Deletes an existing Call. Calls in any status can be deleted.

_Note: Completed Calls which have been deleted are still billable!_

### Assign a Call to a User

    POST /api/calls/:id/user

Assigns the Call to the specified User, removing it from the previous User, if any. The request body must contain the UserID of the User to assign.

_Note: Reassigning a Call to a new User will cause the Call's Planned Start to be reset so that the new User can plan it into their own work schedule. (This does not affect Fixed Appointments)._

### Remove a Call assignment

    DELETE /api/calls/:id/user

Deletes the Call's assigned User. This will also reset the Call's Planned Start and may also reset the Call from Active to Being Planned. It is not possible to remove the assignment from a completed Call.

### Get the User assigned to a Call

    GET /api/calls/:id/user

Gets the User assigned to the specified Call. If the Call is unassigned, this will return an empty JSON object (`{}`).

### Get Call's Questionnaire

    GET /api/calls/:id/questionnaire

Retrieves the Call's questionnaire. This questionnaire will be customised for the call - any items known not to be present will not appear.

#### Response

```javascript
{
  "QuestionnaireID": 1,
  "Caption": "Test questionnaire",
  "Forms": [
    {
      "FormID": 1,
      "Caption": "Survey form",
      "Questions": [
        {
          "QuestionID": 1,
          "Caption": "ID",
          "Type": 7,
          "Required": false,
          "ReadOnly": false
        },
        {
          "QuestionID": 2,
          "Caption": "Numeric",
          "Type": 2,
          "Required": false,
          "ReadOnly": false,
          "DecimalPlaces": 0
        },
        {
          "QuestionID": 3,
          "Caption": "Small text",
          "Type": 1,
          "Required": false,
          "ReadOnly": false,
          "Rows": 1,
          "Columns": 30
        },
        {
          "QuestionID": 4,
          "Caption": "Big text",
          "Type": 1,
          "Required": false,
          "ReadOnly": false,
          "Rows": 1,
          "Columns": 30
        },
        {
          "QuestionID": 5,
          "Caption": "Single choice",
          "Type": 3,
          "Required": false,
          "ReadOnly": false,
          "Choices": [
            {
              "ChoiceID": 1,
              "Caption": "Option 1"
            },
            {
              "ChoiceID": 2,
              "Caption": "Option 2"
            },
            {
              "ChoiceID": 3,
              "Caption": "Option 3"
            }
          ]
        },
        {
          "QuestionID": 6,
          "Caption": "Multiple choice",
          "Type": 4,
          "Required": false,
          "ReadOnly": false,
          "Choices": [
            {
              "ChoiceID": 4,
              "Caption": "Option A"
            },
            {
              "ChoiceID": 5,
              "Caption": "Option B"
            },
            {
              "ChoiceID": 6,
              "Caption": "Option C"
            }
          ]
        },
        {
          "QuestionID": 7,
          "Caption": "Yes/No",
          "Type": 6,
          "Required": false,
          "ReadOnly": false
        },
        {
          "QuestionID": 8,
          "Caption": "Picture",
          "Type": 10,
          "Required": false,
          "ReadOnly": false,
          "Resolution": 640
        },
        {
          "QuestionID": 9,
          "Caption": "Signature",
          "Type": 11,
          "Required": false,
          "ReadOnly": false
        },
        {
          "QuestionID": 10,
          "Caption": "Time",
          "Type": 9,
          "Required": false,
          "ReadOnly": false
        }
      ],
      "Type": 1
    },
    {
      "FormID": 2,
      "Caption": "Grid form",
      "Questions": [
        {
          "QuestionID": 11,
          "Caption": "Grid numeric",
          "Type": 2,
          "Required": false,
          "ReadOnly": false,
          "DecimalPlaces": 0
        },
        {
          "QuestionID": 12,
          "Caption": "Small text",
          "Type": 1,
          "Required": false,
          "ReadOnly": false,
          "Rows": 1,
          "Columns": 30
        },
        {
          "QuestionID": 13,
          "Caption": "Big text",
          "Type": 1,
          "Required": false,
          "ReadOnly": false,
          "Rows": 5,
          "Columns": 40
        },
        {
          "QuestionID": 14,
          "Caption": "Grid single choice",
          "Type": 3,
          "Required": false,
          "ReadOnly": false,
          "Choices": [
            {
              "ChoiceID": 7,
              "Caption": "Option 1"
            },
            {
              "ChoiceID": 8,
              "Caption": "Option 2"
            },
            {
              "ChoiceID": 9,
              "Caption": "Option 3"
            }
          ]
        },
        {
          "QuestionID": 15,
          "Caption": "Grid multiple choice",
          "Type": 4,
          "Required": false,
          "ReadOnly": false,
          "Choices": [
            {
              "ChoiceID": 10,
              "Caption": "Option A"
            },
            {
              "ChoiceID": 11,
              "Caption": "Option B"
            },
            {
              "ChoiceID": 12,
              "Caption": "Option C"
            }
          ]
        },
        {
          "QuestionID": 16,
          "Caption": "Grid yes/no",
          "Type": 6,
          "Required": false,
          "ReadOnly": false
        },
        {
          "QuestionID": 17,
          "Caption": "Grid picture",
          "Type": 10,
          "Required": false,
          "ReadOnly": false,
          "Resolution": 640
        },
        {
          "QuestionID": 18,
          "Caption": "Grid signature",
          "Type": 11,
          "Required": false,
          "ReadOnly": false
        }
      ],
      "Items": [
        {
          "ItemID": 1,
          "Caption": "Item 1",
          "Attributes": {
            "Manufacturer": "Manufacturer A"
          }
        },
        {
          "ItemID": 2,
          "Caption": "Item 2",
          "Attributes": {
            "Manufacturer": "Manufacturer B"
          }
        },
        {
          "ItemID": 3,
          "Caption": "Item 3",
          "Attributes": {
            "Manufacturer": "Manufacturer C"
          }
        },
        {
          "ItemID": 4,
          "Caption": "Item 4",
          "Attributes": {
            "Manufacturer": "Manufacturer A"
          }
        },
        {
          "ItemID": 5,
          "Caption": "Item 5",
          "Attributes": {
            "Manufacturer": "Manufacturer B"
          }
        },
        {
          "ItemID": 6,
          "Caption": "Item 6",
          "Attributes": {
            "Manufacturer": "Manufacturer C"
          }
        }
      ],
      "Type": 2
    }
  ]
}
```

### Get Call's Questionnaire Mannifest

    GET /api/calls/:id/questionnaire/manifest

Retrieves the Call's questionnaire in manifest format. This format does not contain any layout information and instead just presents a list of all the Questions and Items.

This format is more suitable for applications wishing to extract information from a completed Call, whereas the other format is more appropriate for applications wishing to construct a visual representation of the Call's Questionnaire.

```javascript
{
  "QuestionnaireID": 1,
  "Questions": [
    {
      "QuestionID": 1,
      "Caption": "ID",
      "Type": 7,
      "Required": false,
      "ReadOnly": false
    },
    {
      "QuestionID": 2,
      "Caption": "Numeric",
      "Type": 2,
      "Required": false,
      "ReadOnly": false,
      "DecimalPlaces": 0
    },
    {
      "QuestionID": 3,
      "Caption": "Small text",
      "Type": 1,
      "Required": false,
      "ReadOnly": false,
      "Rows": 1,
      "Columns": 30
    },
    {
      "QuestionID": 4,
      "Caption": "Big text",
      "Type": 1,
      "Required": false,
      "ReadOnly": false,
      "Rows": 1,
      "Columns": 30
    },
    {
      "QuestionID": 5,
      "Caption": "Single choice",
      "Type": 3,
      "Required": false,
      "ReadOnly": false,
      "Choices": [
        {
          "ChoiceID": 1,
          "Caption": "Option 1"
        },
        {
          "ChoiceID": 2,
          "Caption": "Option 2"
        },
        {
          "ChoiceID": 3,
          "Caption": "Option 3"
        }
      ]
    },
    {
      "QuestionID": 6,
      "Caption": "Multiple choice",
      "Type": 4,
      "Required": false,
      "ReadOnly": false,
      "Choices": [
        {
          "ChoiceID": 4,
          "Caption": "Option A"
        },
        {
          "ChoiceID": 5,
          "Caption": "Option B"
        },
        {
          "ChoiceID": 6,
          "Caption": "Option C"
        }
      ]
    },
    {
      "QuestionID": 7,
      "Caption": "Yes/No",
      "Type": 6,
      "Required": false,
      "ReadOnly": false
    },
    {
      "QuestionID": 8,
      "Caption": "Picture",
      "Type": 10,
      "Required": false,
      "ReadOnly": false,
      "Resolution": 640
    },
    {
      "QuestionID": 9,
      "Caption": "Signature",
      "Type": 11,
      "Required": false,
      "ReadOnly": false
    },
    {
      "QuestionID": 10,
      "Caption": "Time",
      "Type": 9,
      "Required": false,
      "ReadOnly": false
    },
    {
      "QuestionID": 11,
      "Caption": "Grid numeric",
      "Type": 2,
      "Required": false,
      "ReadOnly": false,
      "DecimalPlaces": 0
    },
    {
      "QuestionID": 12,
      "Caption": "Small text",
      "Type": 1,
      "Required": false,
      "ReadOnly": false,
      "Rows": 1,
      "Columns": 30
    },
    {
      "QuestionID": 13,
      "Caption": "Big text",
      "Type": 1,
      "Required": false,
      "ReadOnly": false,
      "Rows": 5,
      "Columns": 40
    },
    {
      "QuestionID": 14,
      "Caption": "Grid single choice",
      "Type": 3,
      "Required": false,
      "ReadOnly": false,
      "Choices": [
        {
          "ChoiceID": 7,
          "Caption": "Option 1"
        },
        {
          "ChoiceID": 8,
          "Caption": "Option 2"
        },
        {
          "ChoiceID": 9,
          "Caption": "Option 3"
        }
      ]
    },
    {
      "QuestionID": 15,
      "Caption": "Grid multiple choice",
      "Type": 4,
      "Required": false,
      "ReadOnly": false,
      "Choices": [
        {
          "ChoiceID": 10,
          "Caption": "Option A"
        },
        {
          "ChoiceID": 11,
          "Caption": "Option B"
        },
        {
          "ChoiceID": 12,
          "Caption": "Option C"
        }
      ]
    },
    {
      "QuestionID": 16,
      "Caption": "Grid yes/no",
      "Type": 6,
      "Required": false,
      "ReadOnly": false
    },
    {
      "QuestionID": 17,
      "Caption": "Grid picture",
      "Type": 10,
      "Required": false,
      "ReadOnly": false,
      "Resolution": 640
    },
    {
      "QuestionID": 18,
      "Caption": "Grid signature",
      "Type": 11,
      "Required": false,
      "ReadOnly": false
    }
  ],
  "Items": [
    {
      "ItemID": 1,
      "Caption": "Item 1",
      "Attributes": {
        "Manufacturer": "Manufacturer A"
      }
    },
    {
      "ItemID": 2,
      "Caption": "Item 2",
      "Attributes": {
        "Manufacturer": "Manufacturer B"
      }
    },
    {
      "ItemID": 3,
      "Caption": "Item 3",
      "Attributes": {
        "Manufacturer": "Manufacturer C"
      }
    },
    {
      "ItemID": 4,
      "Caption": "Item 4",
      "Attributes": {
        "Manufacturer": "Manufacturer A"
      }
    },
    {
      "ItemID": 5,
      "Caption": "Item 5",
      "Attributes": {
        "Manufacturer": "Manufacturer B"
      }
    },
    {
      "ItemID": 6,
      "Caption": "Item 6",
      "Attributes": {
        "Manufacturer": "Manufacturer C"
      }
    }
  ]
}
```

_Note: This API will be replaced by `GET /api/calls/:id/questionnaire` using a custom media type in a future version of the API._

### Activate a Call

    PUT /api/calls/:id/commands/activate

Activates the Call with the specified Call ID.

No request body is required so the Content-Length header should be set to zero.

Default response: `204 - No Content` indicating that the activate command has been completed.

### Deactivate a Call

    PUT /api/calls/:id/commands/deactivate

Deactivates the Call with the specified Call ID.

No request body is required so the Content-Length header should be set to zero.

Default response: `204 - No Content` indicating that the deactivate command has been completed.

### Withdraw a Call

    PUT /api/calls/:id/commands/withdraw

Withdraws (cancels) the Call with the specified Call ID.

No request body is required so the Content-Length header should be set to zero.

Default response: `204 - No Content` indicating that the withdraw command has been completed.

