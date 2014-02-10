The Web API is a new REST based interface to key parts of the TeamHaven Server business layer. It is available under the /api URL of a TeamHaven server, and it is available via HTTPS at https://www.teamhaven.com/api.  

# Authorisation
Authorisation is done using the standard HTTP Authorization header. There are two authorisation schemes, both of which use the same basic format for a set of TeamHaven credentials:

``username/account:password``

Typically, authorisation should be performed with HTTP Basic authorisation, using Base64 encoded TeamHaven credentials.

``Authorization: Basic c3RvbnkvdGVzdDp0ZXJyaWVy``

However, for debugging purposes, it is also possible to provide unencoded credentials using "TeamHaven" as the authentication scheme name rather than "Basic".

``Authorization: TeamHaven username/account:password``

In addition, a standard TeamHaven authentication cookie can also be used, so that if web pages on the TeamHaven website wish to use the WebAPI, they may do so without having to provide any authorisation information, as their requests will already contain the required cookie. This means it is possible to log into the TeamHaven website and review the output of any GET requests via a web browser, provided it can request and display XML or JSON output.

# Content-Type
Request content must be UTF-8 encoded and presented as text/json or application/json.

``Content-Type: application/json; charset=UTF-8``

# Status codes
<dl>
<dt>2xx</dt><dd>Success</dd>
<dt>4xx</dt>
<dd>
  Something was wrong with your request. Check the <code>Message</code> property of the response for more information about what was wrong.
</dd>
<dt>5xx</dt><dd>An exception prevented the server from processing your request, contact support@teamhaven.com for assistance.</dd>
</dl>

# HTTP Redirects
The API HTTP redirection where appropriate. Clients should assume that any request may result in a redirection. Receiving an HTTP redirection is not an error and clients should follow that redirect. Redirect responses will have a Location header field which contains the URI of the resource to which the client should repeat the requests.

# API index

1. [[Collector API|API#collector-api]]
1. [[Logging API|API#logging-api]]
1. [[Auditing API|api#auditing-api]]
1. [[Checkin API|api#checkin-api]]
1. [[Search API|api#search-api]]
1. [[Localisation API|api#localisation-api]]
1. [[Stats API|api#stats-api]]
1. [[Android API|api#android-api]]

---

# Collector API
<ul>
<li>Who am I?</li>
<li>List calls</li>
<li>Get a specific call</li>
<li>Edit a call</li>
<li>Get the questionnaire for a call</li>
<li>Get the answers for a call</li>
<li>Update the answers for a call</li>
<li>List projects</li>
<li>Get information about a specific project</li>
</ul>

## Who am I?

    GET /api/user

Gets information about the logged in user.

### Query String Parameters
<dl>
  <dt>schema</dt>
  <dd>
      <code>true</code> to include the User Attribute Schema in the response.
  </dd>
</dl>

## Projects

    GET /api/user/projects

List all projects the user has access to

    GET /api/user/projects/:id

Gets information about the specified project.

### URL parameters
<dl>
  <dt>id</dt>
  <dd>The Project ID to retrieve.</dd>
</dl>

### Response
```javascript
{
  ProjectID: 1,            // Project ID
  Name: "A test project",  // Project name
  CheckinMode: 0           // Checkin Mode: 0 = Off, 1 = Required
}
```

---

# Logging API

    GET /api/log

List all login sessions matching the specified criteria

### Query String Parameters
<dl>
<dt>severity</dt>
<dd>Return only login sessions with an error at least a severe as level N. The lower the severity number, the worse the issue. Levels 0-3 are actual errors, Levels 4-7 are warnings and debug messages.
<dt>user</dt>
<dd>Only return sessions associated with the specified User ID.
</dl>

    GET /api/log/:ticket

List individual log entries for the given login session.

---

# Auditing API
The Audit Log tracks actions that have affected certain TeamHaven objects, providing an audit trail of who has modified them.

    GET /api/audit/:type/:id

List actions that modified the specified object.

### URL parameters

<dl>
  <dt>type</dt>
  <dd><code>call</code> for the call audit log</dd>
  <dt>id</dt>
  <dd>The TeamHaven ID of the object being audited. Ie, a Call ID when type=<code>call</code></dd>
</dl>

### Response

```javascript
[
  {
    Action: 1,                           // Enum value for the action performed
    Description: "/Actions/ImportCall",  // Localisation label describing the action
    Date: "2013-02-14T12:02:49.807",     // UTC timestamp of when the action was performed
    Count: 42,                           // The total number of objects that were affected by the action
    UserID: 2,                           // The User ID of the user who performed the action
    Username: "admin",                   // The Username of the user who performed the action
    DisplayName: "Administrator",        // The Display Name of the user who performed the action
  },
  {
    /* Next action */
  }
]
```

---

# Checkin API
Checkins allow a user to send status updates about a specific call to the server without having to complete the call itself.

    POST /api/user/calls/:id/checkins

Send a status update.

### URL parameters
<dl>
  <dt>id</dt>
  <dd>The Call ID that the user is sending a status update for</dd>
</dl>

### Body
```javascript
{
  Type: 1,
  Date: '2013-02-01T14:49:40.223',
  LatLng: { Lat: 52.5, Lng: 0.2 },
  Message: 'Arrived at store'
}
```
<dl>
  <dt>Type</dt>
  <dd>
    The type of checkin being posted:
    <ul>
      <li><code>1</code> Arrival - Marks the visit as "In progress"</li>
      <li><code>2</code> Departure - Marks the visit as "Completed" (although the answers may not have been received yet)</li>
      <li><code>3</code> Status update</li>
    </ul>
  </dd>
  <dt>Date</dt>
  <dd>Optional UTC date and time of the checkin.</dd>
  <dt>LatLng</dt>
  <dd>An optional object giving the latitude and longitude of the user's current position.</dd>
  <dt>Message</dt>
  <dd>An optional message</dd>
</dl>

    GET /api/calls/:id/checkins

List the checkins made against the call.

    DELETE /api/calls/:id/checkins

Delete all the user's checkins for the call.

---

# Search API

    GET /api/search?q=:term

Search for Calls, Targets, Users and Projects matching a simple search term. Any users whose Username or Displayname contains the term are returned, as are any Targets whose Name or Details contain the term and any Projects whose Name contains the term.

### Query String parameters
<dl>
  <dt>q</dt>
  <dd>Search term. If numeric, then matching Call ID, Target ID and User IDs will also be returned.</dd>
</dl>

### Response

```javascript
Calls: // An array of matching Calls, or null if no matches
[
  { CallID: 1, ProjectID: 2, ProjectName: "Demo project" }
],
Targets: // An array of matching Targets or null if no matches
[
  { TargetID: 5, Name: "Target 1", Details: "These are the target details", ProjectID: 5, ProjectName: "Demo project" }
],
Users: // An array of matching Users or null if no matches
[
  { UserID: 1, Username: "admin", DisplayName: "Administrator" }
],
Projects: // An array of matching Projects or null if no patches
[
  { ProjectID: 2, ProjectName: "Demo project" }
]
```

---
# Localisation API

    GET /api/localisation/text/:culture/:path

Lists the localised text for a set of labels.

### URL parameters
<dl>
  <dt>culture</dt>
  <dd>An ISO 639-2 language code, eg <code>en</code>for English, or <code>fr</code> for French.</dd>
  <dt>path</dt>
  <dd>Further parts of the path allow a subset of labels to be returned, eg <code>/api/localisation/text/en/CallStatus</code> will return the English translations of all labels beginning with <code>/CallStatus</code>.</dd>
</dl>

### Query String parameters
<dl>
  <dt>platform</dt>
  <dd>
      An optional platform identifier that filters the results to just those flagged as required by the given platform:
      <ul>
        <li><code>pocketpc</code>Windows Mobile</li>
        <li><code>android</code>Google Android</li>
        <li><code>windows8</code>Windows RT and Windows 8</li>
        <li><code>ios</code>Apple iOS</li>
      </ul>
  </dd>
</dl>

# Stats API
The Stats API gives weekly call completion stats trended over the past 52 weeks.

    GET /stats

Get completion statistics for the entire account.

    GET /stats?project=:project

Get completion statistics for all calls in the specified project.

    GET /stats?user=:user

Get completion statistics for all calls assigned to the specified user.

    GET /stats?project=:project&user=:user

Gets completion statistics for all calls in the specified project assigned to the specified user.

### URL Parameters
<dl>
  <dt>project</dt>
  <dd>An optional filter, limiting results to calls in the project with the specified ProjectID.</dd>
  <dt>user</dt>
  <dd>An optional filter, limiting results to calls assigned to the specified UserID.</dd>
</dl>

### Response
The response is an array of 52 integers indicating the number of calls that were completed that week. The first element of the array is the oldest data (from 52 weeks ago), the last element is the most recent week's data.

# Android API
The Android API provides TeamHaven Mobile for Android with specialised interface.

## Latest version

    GET /api/platforms/android/version

Returns information about the most recent version of TeamHaven Mobile for Android.

### Response

```javascript
{
  // Name of the platform
  Platform: "android",

  // Semantic version number of latest release
  Version: "2.0.0",

  // Date users on old versions must upgrade by
  UpgradeBy: "2013-02-01T14:49:40.223",

  // Localisation label of an upgrade notification
  UpgradeNotice: "/Android/UpgradeWarning",

  // Localisation label of a message to display once the UpgradeBy date has passed
  UpgradeError: "/Android/UpgradeError",

  // Url where the latest version can be downloaded from
  UpgradeUrl: "https://play.google.com/store/apps/details?id=com.teamhaven",

  // Url to the user guide
  UserGuideUrl: "https://dl.dropbox.com/s/slrxl22daquhdxh/TeamHaven%20Mobile%20for%20Android%20user%20guide.pdf"
}
```