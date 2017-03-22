The Project Target API provides access to the Target Management functionality of TeamHaven.

* [Get an existing Target](#get-an-existing-target)
* [Create a new Target](#create-a-new-target)
* [Update an existing Target](#update-an-existing-target)
* [Delete an existing Target](#delete-an-existing-target)
* [Target search](#target-search)
* [Assign a User to a Target](#assign-a-user-to-a-target)
* [Remove a Target assignment](#remove-a-target-assignment)
* [Get the User assigned to a Target](#get-the-user-assigned-to-a-target)
* [Search for suitable users](#search-for-suitable-users)

## Get an existing Target

    GET /api/projects/:p/targets/:t[?schema=true]

Get a Target belonging to the specified Project. If ``schema=true``, then the Project Target's Attribute Schema is included in the response.

#### Response
```javascript
{
  "TargetID": 2,
  "Name": "PC World Swindon",
  "Details": "Unit 15 Greenbridge Retail Park\r\nDrakes Way\r\nSwindon SN3 3SG",
  "Attributes": {
    "Address1": "Unit 15 Greenbridge Retail Park",
    "Address2": "Drakes Way",
    "Postcode": "SN3 3SG",
    "Town": "Swindon"
  }
}
```

## Create a new Target

    POST /api/projects/:p/targets

Adds a new Target to the Project.

#### Request

```javascript
{
  "Name": "PC World Swindon",
  "Attributes": {
    "Address1": "Unit 15 Greenbridge Retail Park",
    "Address2": "Drakes Way",
    "Postcode": "SN3 3SG",
    "Town": "Swindon"
  }
}
```

## Update an existing Target

    PUT /api/projects/:p/targets/:t

Updates an existing Target. The changes are overlaid on top of the current record, so incremental changes can be made by just passing in the fields you want to change. To remove an Attribute, specify a empty string as the value.

## Delete an existing Target

Deletes a Target.

    DELETE /api/projects/:p/targets/:t

## Target search

    GET /api/projects/:p/targets

Returns an array of Targets that match the specified search criteria.

### Query String parameters

#### Target.Name
Only return Targets whose Name matches the specified value. `*` can be used as a wildcard.

#### Target.Details
Only return Targets whose Details match the specified value. `*` can be used as a wildcard.

#### ProjectTargetAttribute.Name
Only return Targets whose `Name` Attribute matches the specified value. `*` can be used as a wildcard. Eg: `ProjectTargetAttribute.City=Paris`.

#### Assigned
If `true` then only return Targets which have been assigned to a User. If `false` then only return Targets which have not been assigned to a User.

### Paging and Sorting

The Target Search uses Result Paging semantics, which are controlled through the following Query String parameters:

#### skip
The number of results to skip before this page of results are returned. The default is 0.

#### take
The maximum number of results to return. The default is 50, the maximum is 500. If there are more results available, then the `More` flag will be set to `true` in the JSON response. 

#### output
A comma separated list of the fields to include in the search results. If not specified then a basic set of properties and all of the Attributes are included.

#### sort
The name of a field to sort the results by. The default is `Target.Name`, but can be the name of any of the searchable properties (`Target.Name`, `Target.Details`, `Target.TargetID`, `ProjectTargetAttribute.Name`).

### Response

The response is a [Paged Result](Paged Result), where the `Items` array is a list of Targets that match the search criteria:

```javascript
{
  Items: [
    { TargetID: 1, Name: 'Store 01', ... },
    { TargetID: 2, Name: 'Store 02', ... }
  ],
  More: false
}
```

## Assign a User to a Target

    POST /api/projects/:p/targets/:t/defaultuser

Assigns the Target to the specified User. The request body must contain the UserID of the user to assign.

## Remove a Target assignment

    DELETE /api/projects/:p/targets/:t/defaultuser

Deletes the Target's user assignment and returns it to Unassigned status.

## Get the User assigned to a Target

    GET /api/projects/:p/targets/:t/defaultuser

Gets the User assigned to the specified target. If the Target is unassigned, this will return an empty JSON object (`{}`).

## Search for suitable Users

    GET /api/projects/:p/targets/:t/users

Search for Collectors who meet the Project's Staffing Profile for this Target.

### Response
The response is a [Paged Result](Paged Result), where the `Items` property is an array of Users who match the Staff Profile.