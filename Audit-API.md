The Audit Log tracks actions that have affected certain TeamHaven objects, providing an audit trail of who has modified them.

    GET /api/audit/:type/:id

List actions that modified the specified object.

### URL parameters

<dl>
  <dt>type</dt>
  <dd><code>call</code> or <code>projecttarget</code></dd>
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