The TeamHaven Web API provides an HTTP & JSON based interface to core TeamHaven functionality.

**Please "watch" this repository if you are using the Web API so we can keep you informed of changes.**

## Getting started
The [[API overview|API]] is essential reading to understand the basic principles of how to use the API.

We use [Fiddler](http://www.telerik.com/fiddler) and the [JSON formatter](http://goo.gl/ZDLWY0) extension for Google Chrome when working with the Web API, and we recommend you do too.

## Getting help
Help us to help you: If you have questions about how to use the Web API, please send them to [support@teamhaven.com](mailto:support@teamhaven.com?subject=WebAPI%20question) so that they can be directed to the right people.

Please include the following information:

1. The HTTP method and full URL you are trying to access, eg:

  `PUT /api/projects/23/targets/2341`

2. The Authorization header you are using, eg:

  `Authorization: Basic c3RvbnkvdGVzdDp0ZXJyaWVy`

3. The User-Agent header you are using, eg:

  `User-Agent: app=application name; email=contact email address`

4. The request body you are sending, eg:

```javascript
{
  "Name": "My target name",
  "Attributes":
  {
    "StoreGroup": "Asda"
  }
}
```

5. The response or any error messages you are receiving

### Things to try

#### 403 responses
If you are getting a [403 response](API#403---forbidden), then:

1. Validate that your login credentials work by logging into the TeamHaven website with them.

1. Validate that your Authorization header is correct by calling using them to do `GET /api/user`, which will return your user information (if the header is correct).

2. If possible, perform the operation that you are trying to do via the Web API. Eg: If you are attempting to create a new Target, then open the Project, go into the Target Manager and try to add a new Target.

3. Are you certain you are using the correct IDs?

4. Have you filled out the necessary IDs in the request body as well as in the URL?

#### 404 responses
The API will return a [404 response](API#404---not-found) if either

a) You are correctly authorised, but the ID you are attempting to access really doesn't exist, or  
b) You are attempting to access an ID that doesn't belong to your TeamHaven Account.  

In either case, it is normally using incorrect IDs (Project IDs, Target IDs, User IDs) that are to blame.

#### 429 responses
If you are getting a [429 response](API#429---too-many-requests), your requests are being [throttled](API#request-throttling). This could be because:

a) You have sent too many requests within the indicated time period, or  
b) One or more of the required headers, such as the [User-Agent header](API#user-agent-header) or [Authorization header](API#authorisation), have not been provided or are incorrect.

#### Other responses
See the [Status codes](API#status-codes) section of the [API overview](API) for more possible responses.
