The Pictures API allows Pictures stored in TeamHaven to be retrieved and modified.

### Get a Picture

    GET /api/pictures/:guid[?size=N]

This retrieves the raw bytes that make up the Picture. This can be used directly in an HTML image tag if required.

The `size` parameter resizes the image so it's longest edge is no larger than `N` pixels.

_Note: use of this endpoint for bulk picture exports may result in increased levels of throttling._

### Rotate a Picture

    POST /api/pictures/:guid/rotate

This rotates the Picture 90 degrees clockwise.

_Note: can not be used on Picture Attributes_

### Censor a Picture

    POST /api/pictures/:guid/censor

This marks a Picture as censored.

_Note: can not be used on Picture Attributes_

### Uploading images to Picture Attributes

    PUT /api/users/:id/pictures/:attributename

Uploads a new image to a User Picture Attribute.

    PUT /api/projects/:pid/targets/:id/pictures/:attributename

Uploads a new image to a Target Picture Attribute.

    PUT /api/projects/:pid/itemlists/:lid/items/:id/pictures/:attributename

Uploads a new image to an Item Attribute.

#### Request

The request must be `multipart/form-data` and the file being uploaded must be the first (and only) part.

`attributename` is the name of the attribute, not the Attribute ID.

_Note: Requests can not exceed 64Mb. The maximum acceptable file size will be smaller than this as file size tends to increase when encoded for HTML upload._

#### Response

The response body will be a string containing a Guid.

```json
"1baba0de-e668-424a-abb4-2fcd10442bde"
```

This Guid will the the new Attribute Value for that Picture Attribute.

### Retrieving the images from Picture Attributes

If you know the Guid assigned to the Attribute Value, then you can request it directly:

    GET /api/pictures/:guid[?size=N]

Alternatively, you can use the following:

    GET /api/users/:id/pictures/:attributename[?size=N]

    GET /api/projects/:pid/targets/:id/pictures/:attributename[?size=N]

    GET /api/projects/:pid/itemlists/:lid/items/:id/pictures/:attributename[?size=N]
