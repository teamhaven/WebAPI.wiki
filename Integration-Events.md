Integration Events provide an easy way to ensure that a third party system is kept up to date with changes made to Answers, Calls, Targets and Users in TeamHaven.

Integration Events are exposed through a Microsoft Windows Azure queue. When an update is made in TeamHaven, a new message is added to the queue which summarises the changes made. This information is called an _Integration Event_.

The IntegrationEvent contains information identifying the changed object's type and unique identifier which can in turn be used by the third party system to determine what action should be taken.

Applications wanting to take advantage of the Integration Event queue will follow a common structure:

1. Obtain authorisation to access the queue.
2. Try to fetch the next message from the queue.
3. If there is no message, then wait a short time and go back to step 2.
4. If there was a message then process it.
5. If the processing was successful, delete the message from the queue so it is not processed again.
6. Go back to step 2.

## Authorisation
Before it can process messages from the event queue, an application must first obtain an authorisation token. A token and all the other necessary connection information can be obtained using the following API call:

    GET /api/events/authorisation

This will return a simple JSON object:

```javascript
{
  Token: '?sv=2014-02-14&si=ThirdPartyAccess&sig=hblA4fGlhx4m%2FOcbeS5vlzHceMv7l78bvClRoTaQHMQ%3D',
  Expires: '2014-05-22T01:41:59.4187326Z',
  QueueName: 'events-1234',
  StorageUri:
  {
    PrimaryUri: 'https://teamhaven.queue.core.windows.net',
    SecondaryUri: 'https://teamhaven-secondary.queue.core.windows.net'
  },
  QueueStorageUri:
  {
    PrimaryUri: 'https://teamhaven.queue.core.windows.net/events-1234',
    SecondaryUri: 'https://teamhaven-secondary.queue.core.windows.net/events-1234'
  }
}
```

_Note: Administrator access is required for this API_

The application can continue to use the token without requesting a new one until the expiry time has passed, at which point the token will cease to operate and a new one must be obtained. It is recommended that the application renews the token at least 5 minutes before it expires avoid any access problems.

## Retrieving messages from the queue

### Using the Azure REST API
To get the next message from the queue (and format the XML output to make it readable):
```sh
curl 'https://teamhaven.queue.core.windows.net/events-1/messages?sv=2014-02-14&si=ThirdPartyAccess&sig=X8sxTil1WR3E%2BYTxp3blRAXK%2FoXu5eFu4jwz8a1NX%2BY%3D' | xmllint --format -
```

Which will return XML:

```xml
<?xml version="1.0" encoding="utf-8"?>
<QueueMessagesList>
  <QueueMessage>
    <MessageId>e96d3dc9-4fe5-49f6-b9ac-5feeddc17f81</MessageId>
    <InsertionTime>Wed, 25 Feb 2015 10:06:29 GMT</InsertionTime>
    <ExpirationTime>Wed, 04 Mar 2015 10:06:29 GMT</ExpirationTime>
    <DequeueCount>11</DequeueCount>
    <PopReceipt>AgAAAAMAAAAAAAAARMvEjG5S0AE=</PopReceipt>
    <TimeNextVisible>Fri, 27 Feb 2015 09:19:55 GMT</TimeNextVisible>
    <MessageText>eyJPYmplY3QiOnsiT2JqZWN0VHlwZSI6MTIsIk9iamVjdElEIjo0NzUyNjg4MX0sIlBhcmVudCI6eyJPYmplY3RUeXBlIjo5LCJPYmplY3RJRCI6MzUzM30sIlVzZXIiOnsiVXNlcklEIjo5MTYwNCwiQWNjb3VudElEIjoxfSwiRXZlbnRUeXBlIjo0LCJUaW1lc3RhbXAiOiIyMDE1LTAyLTI1VDEwOjA1OjUwLjg5KzAwOjAwIn0=</MessageText>
  </QueueMessage>
</QueueMessagesList>
```

The `MessageText` element contains a base64 encoded JSON string. Decoding it will return an IntegrationEvent instance.

### Using C\# 
Use NuGet to install the `WindowsAzure.Storage` package.

Once a CloudQueue instance has been created, `GetMessage` can be used to retrieve the next message from the queue. The message body will be an IntegrationEvent instance serialised as JSON.

## Processing messages

The contents of messages in the queue are JSON UTF-8 strings. The JSON representation of an IntegrationEvent looks like this:

```javascript
{
  Object: { ObjectType: 12, ObjectID: 1234 },  // The object that was changed
  Parent: { ObjectType: 9, ObjectID: 5678 },   // The parent of the object that was changed
  EventType: 4,                                // What kind of change was made
  User: { AccountID: 23, UserID: 45 },         // Who made the change
  Timestamp: '2014-05-22T01:41:59.4187326Z'    // When the change occurred
}
```

The following ObjectType values may appear:
- `6` Object is a Target
- `7` Object is a User
- `9` Object is a Project
- `10` Object is a Project Target
- `12` Object is a Call

The following EventType values may appear:
- `1` Object was created
- `2` Object was updated
- `3` Object was deleted
- `4` Call's Answers were Created or Updated

_Note: Only ObjectType 12 and EventType 4 are currently supported._

The `Parent` property indicates which object contains the object that has changed. Typically `Parent.ObjectType` will be `9`, indicating the container is a TeamHaven Project, in which case `Parent.ObjectID` will be the Project's ID.

## Deleting messages
In order to provide a reliable framework for ensuring messages are successfully processed, when a message is retrieved from the queue it is not deleted. Instead it is hidden for a short period of time. If your application crashes while processing the message, this period of time will pass and the message will reappear in the queue, allowing you a second attempt at processing it.

If however your application has successfully processed the message, it must be deleted, otherwise it will reappear and you will find your application constantly processing and reprocessing the same messages rather than handling new ones.

To prevent accidental deletion of the wrong message, two pieces of information are required when deleting a message from a Windows Azure queue: the `MessageID` and a `PopReceipt`. Both of these were included as part of the information returned when the message was fetched from the queue.

### Using the Azure REST API
See the [Windows Azure Storage Queue documentation](https://msdn.microsoft.com/en-us/library/azure/dd179347.aspx).

### Using C\# 
Once a message has been successfully processed, use `DeleteMessage` to remove it from the queue. 

## Example code
[Example 2](https://github.com/teamhaven/WebAPI/tree/master/Examples/Example2) and [Example 3](https://github.com/teamhaven/WebAPI/tree/master/Examples/Example2) in the WebAPI GitHub repository show how to process Integration Events.