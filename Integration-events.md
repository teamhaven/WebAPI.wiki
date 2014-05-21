Integration events provide an easy way to ensure that a third party system is kept up to date with changes made to Answers, Calls, Targets and Users in TeamHaven.

Integration events are exposed through a Microsoft Windows Azure queue. When an update is made, TeamHaven adds a new message containing a JSON representation of an IntegrationEvent instance to the queue. The IntegrationEvent contains information identifying the changed object's type and unique identifier which can in turn be used by the third party system to determine what action should be taken.

Each TeamHaven Account has it's own event queue which is present at the following URL:

`http://teamhaven.queue.core.windows.net/events-:id`

Where `id` is your Account's unique Account ID.

## Authorisation
Before it can process messages from the event queue, an application must first obtain an authorisation token:

    GET /api/events/authorisation

This will return a simple JSON object containing an authorisation token and an expiry time: 

```javascript
{
  Token: '242342423-234-23-423-4-234-2342342-4234',
  Expires: '3234234234234234234'
}
```

The application can continue to use the token without requesting a new one until the expiry time has passed, at which point the token will cease to operate and a new one must be obtained.

## Retrieving messages from the queue
See the standard Microsoft Windows Azure Storage Queue documentation for full information.

Once a CloudQueue instance has been created, `GetMessage` can be used to retrieve the next message from the queue. Once a message has been successfully processed, use `DeleteMessage` to remove it from the queue. 

## IntegrationEvent instances
The contents of messages in the event queue are JSON UTF-8 strings. The JSON representation of an IntegrationEvent looks like this:

```javascript
{
  Object: { ObjectType: 9, ObjectID: 12345 }, // The object that was changed
  EventType: 3                                // What kind of change was made
  User: { AccountID: 23, UserID: 45 },        // Who made the change
  Timestamp: '34345345345345'                 // When the change occurred
}
```

The following ObjectType values may appear:
- `9` Object is a Call
- `10` Object is a Project Target *(Not currently implemented)*
- `11` Object is a User *(Not currently implemented)*

The following EventType values may appear:
- `1` Object was created *(Not currently implemented)*
- `2` Object was updated *(Not currently implemented)*
- `3` Object was deleted *(Not currently implemented)*
- `4` Call's Answers were Created or Updated

