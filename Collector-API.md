The Collector API aims to provide a full set of services required by an online service providing capibilities similar
to _TeamHaven Mobile_.

It is still incomplete and experimental.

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