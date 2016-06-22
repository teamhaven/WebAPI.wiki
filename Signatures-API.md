The Signatures API allows Signatures stored in TeamHaven to be retrieved.

_Note: This API will certainly be changing soon, so please make sure your code is able to identify failed requests and ensure that it takes appropriate action if a failure is encountered._

### Get a Signature

    GET /api/signatures/:guid

The signature is returned as a JPEG image.
