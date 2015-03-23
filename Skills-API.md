The Skills API gives access to the Skill Management functions of TeamHaven.

* [Get the Skill List](#get-the-skill-list)
* [Create a new Skill](#create-a-new-skill)
* [Update an existing Skill](#update-an-existing-skill)
* [Delete a Skill](#delete-a-skill)
* [Get the Skill Levels](#get-the-skill-levels)
* [Update the Skill Levels](#update-the-skill-levels)

## Get the Skill List

    GET /api/skills

Returns an array of Skill Definitions, one for each currently defined Skill.

```javascript
[
  {
    "SkillID": 2,
    "Name": "Demostration Days"
  },
  {
    "SkillID": 1,
    "Name": "Merchandising"
  },
  {
    "SkillID": 3,
    "Name":"Mystery Shopping"
  }
]
```

## Create a new Skill

    POST /api/skills

Creates a new Skill

## Update an existing Skill

    PUT /api/skills/:id

## Delete an existing Skill

    DELETE /api/skills/:id

## Get the Skill Levels

    GET /api/skilllevels

#### Response

The response body contains an array of 10 integers, representing the number of experience points required to reach each level.

```javascript
[1,11,21,31,41,51,61,71,81,91]
```

## Update the Skill Levels

    PUT /api/skilllevels

Updates the Skill Levels.

#### Request

The request body must contain an array of 10 integers, representing the necessary number of experience points required to reach each experience level. Basic sanity checks are performed to ensure that there is an ever-increasing amount of experience required to reach each level.

```javascript
[1,11,21,31,41,51,61,71,81,91]
````