The design of a Questionnaire is described using 7 different object types:

1. [The Questionnaire object](#the-questionnaire-object)
1. [The Form object](#the-form-object)
1. [The Question object](#the-question-object)
1. [The Choice object](#the-choice-object)
1. [The Item object](#the-item-object)
1. [The Caption object](#the-caption-object)
1. [The Binding object](#the-binding-object)

## IDs
With the exception of the Binding object, each of these objects uses a unique ID to identify itself. Using these IDs correctly
is essential to the correct operation of the Questionnaire within the larger context of ensuring that data captured in the field
can be properly reported on later.

The general rule of thumb to follow is that when creating something for the first time, set the ID property to `null` or don't
specify it at all. Such objects will be assigned an ID when the Questionnaire is saved, and you will be able to locate them
in the  Web API response.

When are reusing something that you have already created, then use the ID it was assigned.

## Tips
1. When in doubt, see what the TeamHaven Questionnaire Designer sends. Use the developer tools of your favourite web browser
and monitor what is sent when a Questionnaire is saved.
1. Once you have created a Questionnaire, Question, Item or Choice for the first time, you must reuse the same CaptionID.
If you want to rename something, then use the existing CaptionID, but send a different DefaultCaption. Do not send a new Caption
with a `null` or `undefined` CaptionID.
1. The Web API requires that you always update an _existing_ Questionnaire design. You can't just create a brand new one.
When a Project is created for the first time, a simple starting Questionnaire is created, so there is always something to modify.

## JSON representation of a Questionnaire design

1. Items marked with a `*` are included in Web API responses, but they will be ignored when sent to the server and can be omitted.
1. Items marked with a `+` MUST NOT be included when creating something entirely new, but MUST be included when referencing something previously created.

### The Questionnaire object

The Questionnaire object is the overall container for the design.

```javascript
{
*   QuestionnaireID: 76984,
    Caption:
    {
+       CaptionID: 2776524,
        DefaultCaption: "Questionnaire Caption"
    },
*   DateCreated: "2016-12-14T13:22:01.207+00:00",
*   DateLastModified: "2016-12-19T09:51:24.887+00:00",
    Forms: [ /* An array of Form objects */ ],
*   OriginalID: 72108,
*   ProjectID: 11299,
*   Revision: 11,
*   Status: 4,
*   Version: 93
}
```

#### Notes
The values for `Status` are:  
  `1` - Draft,  
  `2` - Checked,  
  `4` - Active.


### The Form object

The Form object defines an individual Form within the Questionnaire. The Questionnaire object contains an array of Forms.

```javascript
{
+   FormID: 84458,
    Caption:
    {
+       CaptionID: 2674766,
        DefaultCaption: "Form Caption"
    },
    DeleteRole: 3,
    ItemListID: 44415,
    Items: [ /* An array of Item objects */ ],
    Layout: 0,
    ModifyRole: 3,
    Questions: [ /* An array of Question objects */ ],
    Type: 2
}
```

#### Notes

The values for `Type` are:  
  `1` - Survey form,  
  `2` - Grid form

The values for `DeleteRole` and `ModifyRole` are:
  `1` - Administrators only,  
  `3` - Project Managers or Administrators,  
  `5` - Field Managers, Project Managers or Administrators

`ItemListID` and `Items` are only used for Grid Forms, and only one of them should be used at a time. If you want the
Form to load items from an Item List, then use `ItemListID`, otherwise use the `Items` property to manually define an array of Items.


### The Question object

The Questionnaire object represents a single Question. A Form object contains an array of Questions.

```javascript
{
+   QuestionID: 668812,
    Binding:
    {
        BindingType: 1,
        BoundItem: null
    },
    Caption:
    {
+       CaptionID: 2674767,
        DefaultCaption: "Question Caption"
    },
    ReadOnly: false,
    Required: true,
*   Revision: 90,
    Type: 3,

    /* Additional properties dependent on Question Type */

    Choices: [ /* An array of Choice objects */ ] // Single Choice and Multiple Choice
    Columns: 30,             // Text
    DaysPost: 0,             // Date and Date/Time
    DaysPrior: 0,            // Date and Date/Time
    DecimalPlaces: 0,        // Numeric
    EarliestTime: "08:00",   // Time and Date/Time
    LatestTime: "21:00",     // Time and Date/Time
    Minimum: 0,              // Numeric and Text
    Maximum: 9999,           // Numeric and Text
    Prefix: "",              // Numeric
    RegExp: null,            // Text
    Rows: 1,                 // Text
    Suffix: "",              // Numeric
}
```

#### Notes

The values for `Type` are:  
  `1` - Text  
  `2` - Numeric  
  `3` - Single Choice  
  `4` - Multiple Choice  
  `5` - Date & Time  
  `6` - Yes / No  
  `7` - ID (__Do not use__)  
  `8` - Date  
  `9` - Time  
  `10` - Picture  
  `11` - Signature

Several properties are only required for certain Question Types:

- `Choices`: When defining a Single Choice or Multiple Choice question, the property MUST contain an array of Choice objects.
- `Columns`: When defining a Text question, this property is a hint to the rendering engine about how many characters wide the input should be.
- `DaysPost`: For Date and Date & Time questions, this property specifies the maximum number of days in the future the answer can be.
- `DaysPrior`: For Date and Date & Time questions, this property specifies the maximum number of days in the past the answer can be.
- `DecimalPlaces`: For Numeric questions, this property specifies the number of decimal places the answer MUST have (0 to 4).
- `EarliestTime`: For Time and Date & Time questions, this property specifies the earliest acceptable time.
- `LatestTime`: For Time and Date & Time questions, this property specifies the latest acceptable time.
- `Minimum`: For Numeric questions, this specifies the smallest acceptable value (-9999 to 9999). For Text questions this specifies the minumum number of characters that must be entered (0 to 1024).
- `Maximum`: For Numeric questions, this specifies the largest acceptable value (-9999 to 9999). For Text questions this specifies the maximum number of characters that can be entered (0 to 1024).
- `Prefix`: For Numeric questions, a hint to the rendering engine to place this text in front of the input field.
- `Rows`: For Text questions, a hint to the rendering engine about how many lines deep the input box should be.
- `Suffix`: For Numeric questions, a hint to the rendering engine to place this text at the end of the input field.


### The Choice object

The Choice object defines one of the options that the user can select in response to a Single Choice or Multiple Choice question.

```javascript
{
+   ChoiceID: 661792,
    Caption:
    {
+       CaptionID: 2674768,
        DefaultCaption: "Choice Caption",
        ReportingCaption: "Choice"
    }
}
```

#### Notes

Unlike other objects which have a Caption property, the Choice's caption can specify an optional `ReportingCaption` which TeamHaven's
reporting engine will use rather than the `DefaultCaption`.


### The Item object

Grid Forms ask the same set of Questions for each Item in a set of Items. These Items can be loaded from an Item List or they
can be defined statically by the `Items` property of the Form, in which case it should be an array of Item objects.

```javascript
{
    ItemID: 643523,
    Caption:
    {
        CaptionID: 1243562,
        DefaultCaption: "Item Caption"
    }
}
```

### The Caption object

Most parts of the Questionnaire have a textual content that is displayed to the user. The Caption object defines that content.

```
{
    CaptionID: 2674768,
    DefaultCaption: "The Caption Displayed On The Questionnaire",
    ReportingCaption: "The Caption used in Reports"
}
```

### The Binding object

Questions can optionally be "bound" to other parts of TeamHaven. When a Question is bound to something, it's answer defaults
to the current value of the bound item and when the visit is completed, the bound item's value will be updated with the answer's value.

For Questions which are not bound, `null` can be used as the value for the Question's `Binding` property.

```
{
    BindingType: 4,
    BoundItem: "AttibuteName"
}
```

#### Notes

`BindingType` values are:  
  `1` - Not bound,  
  `2` - Bound to a Target property,  
  `3` - Bound to a User property,  
  `4` - Bound to a Call property,  
  `5` - Load the previous visit's answer,  
  `6` - Bound to an Item property,

`BoundItem` is not required for BindingType 1 and 5 and for other types it should be the name of an Attribute from the relevent entity's Attribute Schema.
