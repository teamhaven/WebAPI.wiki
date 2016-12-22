1. [Get a Questionnaire's Design](#get-a-questionnaires-design)
1. [Update a Questionnaire's Design](#update-a-questionnaires-design)

> Hint: Before attempting to use this API to modify Questionnaires, make sure you are familiar with how the [TeamHaven Questionnaire Designer](https://www.teamhaven.com/docs/Manual/Questionnaire-Overview) works.

### Get a Questionnaire's Design

    GET /api/projects/:pid/questionnaires/:id

Retrieves the [Questionnaire Design](Questionnaire-Design) of a specific Questionnaire.

#### Response
The response body is the JSON representation of the [Questionnaire Design](Questionnaire-Design).


### Update a Questionnaire's Design

    PUT /api/projects/:pid/questionnaires/:id

Updates the design of a Questionnaire, automatically creating a new version if the updates are significant.

#### Request
The request body should be the JSON representation of the updated [Questionnaire Design](Questionnaire-Design).

#### Response
The response body is the JSON representation of the updated [Questionnaire Design](Questionnaire-Design).

This will differ from what was sent in the following ways:

1. FormIDs, QuestionIDs, ChoiceIDs and ItemIDs will be assigned to those elements that didn't already have them.
2. If a significant change was made to the design of the Questionnaire, then the QuestionnaireID and Version number will be updated.

_Note: If the QuestionnaireID has changed, then make sure you use this new value in future API calls._
