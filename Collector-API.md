The Collector API aims to provide a full set of services required by an online service providing capibilities similar
to _TeamHaven Mobile_.

It is still incomplete and experimental.

1. Profile
1. Settings
1. Projects
1. Vacancies
1. Messages


## Profile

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

## Vacancies

    GET /api/user/vacancies

## Messages

    GET /api/user/messages

Gets a list of messages from the user's Inbox, most recent first.

    POST /api/user/messages/:id

Sets the user's response to a message