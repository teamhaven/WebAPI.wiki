_Note: This is an internal TeamHaven API and may be removed or changed without warning_

Provides an API to monitor the error &amp; debugging log.

    GET /api/log

List all login sessions matching the specified criteria

### Query String Parameters
<dl>
<dt>severity</dt>
<dd>Return only login sessions with an error at least a severe as this. The lower the severity number, the worse the issue. Levels 0-3 are actual errors, Levels 4-7 are warnings and debug messages.
<dt>user</dt>
<dd>Only return sessions associated with the specified User ID.
</dl>

    GET /api/log/:ticket

List individual log entries for the given login session.
