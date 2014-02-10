A quick search API powering the toolbar's search box.

    GET /api/search?q=:term

Search for Calls, Targets, Users and Projects matching a simple search term. Any users whose Username or Displayname contains the term are returned, as are any Targets whose Name or Details contain the term and any Projects whose Name contains the term. Also returns
any Calls, Targets or Users whose ID matches the search term.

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
