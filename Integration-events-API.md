Integration events provide an easy way to ensure that a third party system is kept up to date with changes made to Answers, Calls, Targets and Users in TeamHaven.

By handling these events, a third party application can be notified when changes occur and then use the relevant portion of the API to fetch the updated entity and refresh it's own copy.

Integration events are exposed through a Microsoft Windows Azure queue. When an update is made, TeamHaven adds a new message containing a JSON representation of an IntegrationEvent instance to the queue. The IntegrationEvent contains information identifying the changed object's type and unique identifier which can in turn be used by the third party system to determine what action should be taken.

Each TeamHaven Account has it's own event queue which is present at the following URL:

`http://teamhaven.queue.core.windows.net/events-:id``

Where `id`
The receiving application can pull messages from the queue and process them.