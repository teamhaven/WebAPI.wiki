The Upload API provides an interface that allows TeamHaven Mobile clients to upload Pictures to the server. When a Picture is uploaded the server responds with a `Guid` which can be used as the Answer to a Picture Question.

  POST /api/uploads

Upload a file to the server


   HEAD /api/uploads/:guid

Check to see if a file still exists on the server.

#### Response

`204 - No Content` - Indicates that the file exists on the server.  
`404 - Not Found` - Indicates that the file does not exist on the server.