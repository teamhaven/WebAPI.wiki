The Web API is a new REST based interface to key parts of the TeamHaven Server business layer. It is available under the `/api` URL of TeamHaven web servers.  

1. [Authorisation](#authorisation)  
1. [Content-Type header](#content-type-header)  
1. [User-Agent header](#user-agent-header)  
1. [Request throttling](#request-throttling)
1. [Status Codes](#status-codes)  
1. [HTTP Redirects](#http-redirects)  
1. [API versioning](#api-versioning)  
1. [Domain name and Protocol selection](#domain-name-and-protocol-selection)
1. [General recommendations](#general-recommendations)  

# Authorisation
Authorisation is done using the standard HTTP `Authorization` header. There are two authorisation schemes, both of which use the same format for a set of TeamHaven credentials:

`username/account:password`

For maximum compatibility with HTTP, authorisation should be performed with HTTP Basic authorisation, using Base64 encoded TeamHaven credentials.

`Authorization: Basic c3RvbnkvdGVzdDp0ZXJyaWVy`

However, for debugging purposes, it is also possible to provide unencoded credentials using "TeamHaven" as the authentication scheme name.

`Authorization: TeamHaven username/account:password`

In addition, a standard TeamHaven authentication cookie can also be used, so that if web pages on the TeamHaven website wish to use the WebAPI, they may do so without having to provide any authorisation information, as their requests will already contain the required cookie. This means it is possible to log into the TeamHaven website and review the output of any GET requests via a web browser, provided it can request and display XML or JSON output.

## Authorisation on dedicated servers
Dedicated servers do not require an account to be specified, and any account that is provided will be ignored. In such cases, the following Authorization header value is required:

`username:password`

# Content-Type header
Request content must be UTF-8 encoded and presented as `application/json`.

`Content-Type: application/json; charset=UTF-8`

# User-Agent header
The API expects the User-Agent header to conform to the following syntax:

`User-Agent: app=application name; email=contact email address`

Optionally you may also include version information:

`User-Agent: app=application name; v=2.1.3241; email=contact email address`

*Other User-Agent values may be accepted for minor usage, but sustained usage will result in a `400 - Bad Request` response.*

We use this information so we know who is using the Web API and also so we can keep developers informed about upcoming changes and get in touch with them should an application cause any problems. Requests containing no User-Agent header or a User-Agent header not conforming to the above syntax may be subject to increased throttling.

## User-Agent verification
To ensure the validity of the email address supplied in the User-Agent header, it will occasionally receive automated emails that require a confirmation link to be clicked on. If three successive attempts to verify the email address fail, then the API will start responding with `400 - Bad Request`.  

_Note: User-Agent verification has not been implemented yet._

## Request throttling
In order to prevent abuse, the Web API implements rate throttling. Once your API requests have passed the throttling thresholds, further responses will receive a [429 - Too Many Requests](#429---too-many-requests) response until the end of the throttling period.

Applications **MUST** inspect the `Retry-After` header and pause until this time has been reached. Failure to do so will cause further requests to count against your API usage, causing prolonged periods of throttling.

We suggest logic similar to this:

```c#
/// <summary>
/// This class wraps a System.Net.Http.HttpClient and provides a simple GetAsync
/// method which automatically pauses when the server returns a 429 - Too Many Requests
/// response and retries the request after the indicated Retry-After interval has passed.
/// </summary>
public class MyHttpClient
{
  HttpClient client;

  public MyHttpClient(HttpClient realHttpClient)
  {
    this.client = realHttpClient;
  }

  public async Task<HttpResponseMessage> GetAsync(string requestUri)
  {
    while (true) // TODO: Waiting indefinitely is a bit naive
    {
      var response = await client.GetAsync(requestUri);
      if ((int)response.StatusCode != 429) return response;
  
      var retryAfter = response.Headers.RetryAfter.Delta ?? TimeSpan.FromMinutes(5);
      Console.WriteLine("Request limit exceeded, sleeping for {0:n0} minutes...", retryAfter.TotalMinutes);
      await Task.Delay(retryAfter);
    }
  }
}
```

_Note: TeamHaven reserves the right to adjust throttling parameters as required without notice._

# Status codes

## 2xx - Success responses
Any status code in the range `200` - `299` indicates that the request was successful. The actual status code value will vary according to the specific API being used.

## 3xx - Redirect responses

### 301 - Moved Permanently
Resource has permanently moved to a new location. This old location is being maintained for backwards compatibility only and may be removed in the future. Update your code to reflect the new location.

### 302 - Moved Temporarily
Resource has temporarily been moved to a different location, resubmit your request to the new location.

## 4xx - Client-side error responses

### 400 - Bad Request
Something was wrong with your request. Check the `Message` property of the response for more information about what was wrong.
Make sure that your request is valid - check the headers and the content.

### 401 - Unauthorized
The resource you are trying to access requires authorisation and you have not provided any credentials. Make sure you have provided a valid Authorization header, and that the Username, Password and Account are correct.

### 403 - Forbidden
The credentials contained in the `Authorization` header do not permit access to the requested resource.

### 404 - Not Found
The requested resource could not be found. Make sure the URL is correct, and if it is, make sure that the ID of the resource you are trying to access is also correct. Eg:  

`/api/call/1234` - This is incorrect because the API URL is `/api/calls` (not `/api/call`).

`/api/calls/4567` - This might return 404 because Call ID 4567 does not exist.

### 410 - Gone
The resource you are trying to access has been deprecated and subsequently removed from the API. Update your application to use the latest version of the API.

### 422 - Unprocessable Entity
The request was correctly structured, but semantically invalid. Eg, trying to submit a Questionnaire with invalid Answers, or attempting to create a User without a Username. Check the response body for more information about what went wrong.

### 429 - Too Many Requests
Too many requests have been made and you are now being [throttled](#request-throttling). The `Retry-After` header will indicate how long (in seconds) the agent must wait before new requests will be serviced. Make no more requests until then. Eg:  

```c#
if (response.StatusCode == 429) Thread.Sleep(Int32.Parse(response.Headers["Retry-After"]));
```

## 5xx - Server-side error responses
Status codes in the range 500 - 599 indicate that an error occurred on the server while processing the request. If 5xx responses persist, please contact support@teamhaven.com for assistance and be sure to include the full HTTP request you are making, including the full URL, the HTTP verb, the Authorization and Accept headers, and the body content.

# HTTP Redirects
The API uses HTTP redirection where appropriate. Clients should assume that any request may result in a redirection. Receiving an HTTP redirection is not an error and clients should follow that redirect. Redirect responses will have a Location header field which contains the URI of the resource to which the client should repeat the requests.

# API versioning

## The Accept header (Not implemented)
The API uses the Accept header to allow applications to identify a version-specific format of a resource:

`Accept: application/vnd.teamhaven+json; v=1` - This requests version 1 of a resource representation to be returned in JSON encoding.

In cases where the Accept header is not specified, or a generic MIME type such as `application/json` is requested, then the most recent version of API will be used.

Other values of the Accept header may result in a `406 - Not Acceptable` response.

## URLs and status codes
Wherever possible, TeamHaven will use the same URL for the same resource between all API versions. For instance, API v1 and API v2 will both use `/api/calls/:id` to access a Call. However, v2 of the API may return a different representation of the Call. To select between the two different representations, use the `Accept` header described above.

In situations where a part of the API has been removed, the API will return a `410 - Gone` response, indicating that the resource no longer exists.

If the API has been moved to a different URL, then the server will respond with `301 - Moved Permanently` and the `Location` header of the response will indicate the new URL. If your application starts receiving 301 responses, then please review the relevant parts of the API documentation and update your application accordingly.

# Domain name and Protocol selection
Servers may be visible via a variety of domain names and protocols. The [Server Information API](server-information-api) returns information that can be used to determine the canonical domain name and protocol that should be used to contact it.

If the API returns both an HTTP and an HTTPS endpoint, it is recommended that clients use the HTTPS variant.

# General recommendations
1. Always use HTTPS when connecting to the API to prevent your credentials from being intercepted by packet-sniffers.
1. Be prepared for the API to return `301` and `302` redirect responses and resubmit your request to the new location.
1. Flag `301` responses to a developer so they are aware that the application is using deprecated URLs.
1. Never assume that your API call will succeed - always check the response status code.
1. In order to avoid reaching throttling limits, ensure your code is optimised so that it does not make unnecessary repeated requests.