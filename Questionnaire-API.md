### Get a Questionnaire's Design

    GET /api/projects/:pid/questionnaires/:id

Retrieves the design of a specific Questionnaire.

#### Response
TODO

### Update a Questionnaire's Design

    PUT /api/projects/:pid/questionnaires/:id

----

_Note: The Questionnaire API is not yet available, but some other portions of the Web API do return Questionnaire-related information. This page currently just documents that information._

### Form types
* `1` - Survey Form
* `2` - Grid Form

### Question types
* `1` - Text
* `2` - Numeric
* `3` - Single Choice
* `4` - Multiple Choice
* `5` - Date & Time
* `6` - Yes / No
* `7` - ID
* `8` - Date
* `9` - Time
* `10` - Picture
* `11` - Signature