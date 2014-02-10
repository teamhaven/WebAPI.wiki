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
