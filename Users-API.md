The Users API provides access to the User Management functionality of TeamHaven.

* [Get an existing user](#get-an-existing-user)  
* [Create a new user](#create-a-new-user)  
* [Delete an existing user](#delete-an-existing-user)  
* [Update an existing user](#update-an-existing-user)  
* [User search](#user-search)  
* [Find users closest to the specified position](#find-users-closest-to-the-specified-position)  
* [User settings](#user-settings)
* [User work history](#user-work-history)
* [User login history](#user-login-history)

## Get an existing user

    GET /api/users/:u[?schema=true]

Gets the specified user. If ``schema=true`` is present, then the User's Attribute Schema is included in the response.

## Update an existing user

    PUT /api/users/:u

Updates the specified User. The updated version of the User is returned in the response body.

## Create a new user

    POST /api/users

Creates a new User. The newly created User is returned in the response body.

### Request body

```javascript
{
  "Username": "myusername",
  "DisplayName": "My Name",
  "Password": "secret",
  "Attributes":
  {
    "FirstName": "My",
    "LastName": "Name",
    "Email": "me@company.com"
  }
}
```
_Note: Currently only Collectors can be created using this method._

## Delete an existing user

    DELETE /api/users/:u

Deletes a User.

## User search

    GET /api/users[?output=:output][&sort=:sort][&Take=:take][&Skip=:skip]

Returns an array of Users that match the specified search criteria.

### Query String parameters

There are many parameters and they fall into these categories:

- Filters
- Output properties
- Sorting
- Paging

#### Filters

##### User.Username
Only return Users whose Username matches the specified value. `*` can be used as a wildcard.

##### User.DisplayName
Only return Users whose DisplayName matches the specified value. `*` can be used as a wildcard.

##### User.Role
Only return Users with the specified Role.

##### UserAttribute.Name
Only return Users whose 'Name' Attribute matches the specified value. `*` can be used as a wildcard. Eg: <code>UserAttribute.Email=*@teamhaven.com</code>

##### LowestRole
Only return Users with the specified Role or a higher one.

##### HighestRole
Only return Users with the specified Role or a lower one.

##### Collector
Only return Users who can collect Calls.

##### ProjectID
Only return Users who have been granted access to the specified Project. Collectors have access if they have been assigned to any Calls or Targets. Project Managers, Field Managers and Clients must be explicitly given access.  
_Note: Administrators are not returned in this list, because they always have access to every project._

Role values are:

`1` - Administrator  
`2` - Collector  
`3` - Project Manager  
`4` - Client  
`5` - Field Manager  

#### Output properties
The `output` parameter is a comma separated list of the User properties which should be included in the results. If not specified then it defaults to `User.UserID,User.Username,User.DisplayName`.

Valid property names are: `User.UserID`, `User.Username`, `User.DisplayName`, `User.Role`, `User.Rating`, `UserAttribute.<AttributeName>`.

If a requested property is blank, it will not appear in the JSON response, as null values are never returned by the Web API.

#### Sorting
The `sort` parameter is a comma separated list of User properties. Sorting of each property is done in ascending order by default. Append a `-` to the end of a property name for a descending sort.

#### Paging
The search API returns a [[Paged Result]] and so accepts the standard `Skip` and `Take` parameters.

## Find users closest to the specified position

    GET /api/users/closest?position=:latlng&radius:r[&incumbent=:u]

Returns an array of up to 5 Collectors who are the closest to the specified position.

### Query String parameters

#### position
The latitude and longitude centre of the search area. Must be specified as a pair of floating point numbers using ',' as a separator and '.' as the decimal point. Eg: 12.4323,-23.213.

#### radius
The search radius, specified in miles.

#### incumbent
The UserID of a User who should always be included in the list of results, even if they do not meet the search criteria.

## User settings

    GET /api/users/:id/settings

Returns the selected User's settings

    PUT /api/users/:id/settings

Updates the selected User's settings

## User work history

    GET /api/users/:id/history

Returns a list of the Projects the selected User has worked on in the last 5 years.

## User login history

    GET /api/users/:id/logins[?take=N][&skip=N]

Returns the user's login history.