_Note: This API is under development and may change without notice._

#### Managing Item Lists
1. [List all Item Lists](#list-the-item-lists-in-a-project)
1. [Get an Item List](#get-an-item-list)
1. [Update an Item List](#update-an-existing-item-list)
1. [Delete an Item List](#delete-an-existing-item-list)
1. [Create a new Item List](#create-a-new-item-list)
1. [Create a new version of an existing Item List](#create-a-new-version-of-an-existing-item-list)
1. [Get an Item List Schema](#get-an-item-list-schema)

#### Item List contents
1. [Search for Items within an Item List](#search-for-items-within-an-item-list)
1. [Get an Item](#get-an-item)
1. [Update an Item](#update-an-item)
1. [Create an Item](#create-an-item)
1. [Delete an Item](#delete-an-item)

#### Category Management
1. [Get an Item for a specific Category](#get-an-item-for-a-specific-category)
1. [Update an Item for a specific Category](#update-an-item-for-a-specific-category)

### List the Item Lists in a Project

    GET /api/projects/:pid/itemlists

Returns an array of all the Item Lists in the specified Project. Only the latest version of each Item List is returned.

### Get an Item List

    GET /api/projects/:pid/itemlists/:id

Retrieves a specific Item List.

#### Response

```javascript
{
  ItemListID: 12,   // The Item List's unique ID
  Name: 'My list',  // The Item List's name
  Version: 3,       // The Item List's version number,
  Status: 3,        // The Item List's status (1 = Draft, 3 = Active)
  RootItemListID: 1 // The ID of version 1 of this Item List
}
```

### Update an existing Item List

    PUT /api/projects/:pid/itemlists/:id

Updates the properties of an existing Item List

#### Request body

```javascript
{
  Name: 'My list',         // The name of the Item List
  VariesByAttributeID: 99  // The Target AttributeID that defines the categories that this Item List varies by
}
```

_Note: Once an Item List has been defined as variable and activated for the first time, it is not possible to switch it
between normal and variable by changing the VariesByAttributeID._

### Delete an existing Item List

    DELETE /api/projects/:pid/itemlists/:id

Deletes the specified Item List.

_Note: It is not possible to delete active Item Lists._

### Create a new Item List

    POST /api/projects/:pid/itemlists

Creates an entirely new Item List.

#### Request body

```javascript
{
  Name: 'My item list',     // The name of the Item List
  VariesByAttributeID: null // The Target Attribute ID that this Item List will vary by, or null otherwise
}
```

### Create a new version of an existing Item List

    POST /api/projects/:pid/itemlists/:id?[empty=true]

Creates a new version of an existing Item List, optionally copying the contents.

_Note: If the current version of the Project's Questionnaire references the original Item List, then it will be automatically updated to reference the new version of the Item List, potentially creating a new version of the Questionnaire if the current version has already been activated._

#### Request parameters

`empty` - If `true` then the new version will be created empty. If `false` then the contents of the original Item List will be copied into the new version.

### Get an Item List Schema

    GET /api/projects/:pid/itemlists/:id/schema

Retrieves a specific Item List's Attribute Schema.


## Managing Item List contents

### Search for Items within an Item List

    GET /api/projects/:pid/itemlists/:lid/items?[output=:output]&[sort=:sort]

Searches for Items matching the specified criteria and returns a [Paged Result](Paged-Result).

#### Request parameters

- `Item.Name` - A wildcarded string that the Item's name must match.
- `ItemAttribute.AttributeName` - A wildcarded string that the Item's `AttributeName` attribute must match.
- `output` - A comma separated list of Item fields to include in the output. By default just `Item.ItemID` is included.
- `sort` - A comma separated list of Item fields to sort by. Fields are sorted in ascending order unless a `-` is appended to the field name.

Eg:

    GET /api/projects/1/itemlists/2/items?ItemAttribute.Manufacturer=Acme&output=Item.ItemID,Item.Name&sort=Item.Name-

#### Item field names
- `Item.ItemID` - The Item's ID.
- `Item.Name` - The Item's name.
- `ItemAttribute.AttributeName` - The Item's `AttributeName` attribute.

### Get an Item

    GET /api/projects/:pid/itemlists/:lid/items/:id

### Update an Item

    PUT /api/projects/:pid/itemlists/:lid/items/:id

### Create an Item

    POST /api/projects/:pid/itemlists/:lid/items

Adds an Item to an Item List.

#### Request body
```javascript
{
  ItemID: null,            // If null then a new Item will be created. Otherwise this existing Item will be added
  Name: "My new item",     // The Item's name, or null if adding an existing Item
  Attributes:              // The Item's Attributes, or null if adding an existing Item
  {
    "Manufacturer": "Acme"
  }
}
```

_Note 1: It is not possible to modify the contents of active Item Lists._  
_Note 2: TeamHaven assumes that Items only belong in one chain of Item Lists (eg, all versions). Care should be taken to ensure that you don't add an existing Item to different Item Lists._

### Delete an Item

    DELETE /api/projects/:pid/itemlists/:lid/items/:id

Deletes an Item from an Item List.

_Note: It is not possible to modify the contents of active Item Lists._

## Category Management

The category-specific properties for Items in an Item List can be retrieved and modified using these APIs.

### Get an Item for a specific Category

    GET /api/projects/:pid/itemlists/:lid/categories/:cat/items/:id

Retrieves the specified Item from the Item list and populates it's Variable Attributes with Category information for the specified category. The response will also include normal Attribute Values.

#### Request parameters

`pid` - The Project ID of the Project that contains the Item List.  
`lid` - The Item List ID of the Item List that contains the Item.  
`cat` - The Category to use when determining the Variable Attribute Values (not case-sensitive).  
`id` - The Item ID of the Item to retrieve.  

Eg: `GET /api/projects/1/itemlists/2/categories/pc world/items/3`

#### Response body
```javascript
{
  ItemID: 1,
  Name: "My product",
  Attributes:
  {
    Manufacturer: "Acme",
    Present: "Yes"
  }
}
```

### Update an Item for a specific Category

    PUT /api/projects/:pid/itemlists/:lid/categories/:cat/items/:id

Updates the Category information for the specified Item.

_Note: Only Category information is updated, to change other properties or attributes of an Item, use the Update Item API._

#### Request parameters
_Parameters are the same as for retrieving an Item's Category information._

#### Request body
_Body is the same as that returned when retrieving an Item's Category information._

#### Response body
The updated Item will be returned in the response body.
