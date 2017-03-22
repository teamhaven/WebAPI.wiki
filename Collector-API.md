The Collector API aims to provide a full set of services required by an online service providing capabilities similar
to _TeamHaven Mobile_.

_Note: It is still incomplete and experimental._

1. [Profile](#profile)
1. [Settings](#settings)
1. [Projects](#projects)
1. [Calls](#calls)
1. [Vacancies](#vacancies)
1. [Self Assignment](#self-assignment)
1. [Messages](#messages)
1. [Skills](#skills)

## Profile

    GET /api/user

Returns the User's Profile.

### Query String Parameters
<dl>
  <dt>schema</dt>
  <dd>
      <code>true</code> to include the User Attribute Schema in the response.
  </dd>
</dl>

    PUT /api/user

Updates the User's Profile.

    POST /api/user/password

Changes the User's password.

## Settings

    GET /api/user/settings

Gets the User's settings.

    PUT /api/user/settings

Updates the User's settings.

## Projects

    GET /api/user/projects

List all projects the user has access to

    GET /api/user/projects/:id

Gets information about a specific project.

### URL parameters
<dl>
  <dt>id</dt>
  <dd>The Project ID to retrieve.</dd>
</dl>

## Calls

    GET /api/user/calls

Gets a list of the Calls assigned to the User.

    POST /api/user/projects/:pid/targets/:tid/calls

Creates a new Call assigned to the User.

#### Request body

```javascript
{
  ProjectID: 2342,                     // The Project
  TargetID: 35423,
  EarliestDate: "2015-12-13T00:00:00", // Times have no meaning for EarliestDate or
  LatestDate: "2015-12-19T00:00:00",   // LatestDate and will be ignored,
  PlannedStart: "2015-12-14T14:00:00", // The date & time the Collector expects to start the Call
  PlannedDuration: 45,                 // The expected duration of the Call, in minutes (optional)
  Attributes: {
    AttributeName1: "Attribute Value 1",
    AttributeName2: "Attribute Value 2"
  }
}
```

## Vacancies

    GET /api/user/vacancies

Gets a list of the vacancies available to the user. This includes Calls to which the user has assigned themselves to, but which have not yet been activated by the Project Manager.

    GET /api/user/vacancies/ignore

Gets a list of the vacancies that the user has indicated they are not interested in.

    PUT /api/user/vacancies/ignore/:id

Ignore a specific Vacancy. The `id` is the Vacancy's Call ID.

    DELETE /api/user/vacancies/ignore/:id

Unignore a Vacancy. The `id` is the Vacancy's Call ID

## Self Assignment

    PUT /api/user/calls/:id

Claim a vacant Call (assigns the User to the Call).

    DELETE /api/user/calls/:id

Release a previously claimed Call (unassigns the User from the Call).

## Messages

    GET /api/user/messages

Gets a list of messages from the user's Inbox, most recent first.

    GET /api/user/messages/:id

Marks the specified message as read.

    POST /api/user/messages/:id

Sets the user's response to a message.

## Skills

    GET /api/user/skills

Gets a list of the User's Skills.
