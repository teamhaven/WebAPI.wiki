Checkins allow a user to send status updates about a specific call to the server without having to complete the call itself.

Checkins are intended to be delivered asynchronously, in the background rather than being batched up and sent as part of a TeamHaven Mobile synchronisation process. The intended use case is to provide close to real-time information to office staff about where reps are and which calls are underway.

## Create a checkin

    POST /api/user/checkins

Send a status update.

### Body
```javascript
{
  Type: 1,
  CallID: 5623,
  Date: '2013-02-01T14:49:40.223',
  LatLng: { Lat: 52.5, Lng: 0.2 },
  Message: 'Arrived at store'
}
```
<dl>
  <dt>Type</dt>
  <dd>
    Optional type of checkin being posted. If omitted, then `Status update` is assumed.
    <ul>
      <li><code>1</code> Arrival - Indicates that the User has arrived at a specific location.</li>
      <li><code>2</code> Departure - Indicates that the User has left a specific location.</li>
      <li><code>3</code> Status update - Used to send an an arbitrary status update.</li>
      <li><code>4</code> Left home - Indicates that the User has left home to begin their work day.</li>
      <li><code>5</code> Returned home - Indicates that the User has returned home and finished their work day.</li>
    </ul>
  </dd>
  <dt>CallID</dt>
  <dd>Optional Call ID used to indicate which Call the has checked into. Not required for <code>Left home</code>, <code>Returned home</code> or <code>Status update</code>.</dd>
  <dt>Date</dt>
  <dd>Optional UTC date and time of the checkin. If omitted, then the server's current UTC time is used.</dd>
  <dt>LatLng</dt>
  <dd>An optional object giving the latitude and longitude of the user's current position.</dd>
  <dt>Message</dt>
  <dd>An optional message</dd>
</dl>

## List the checkins made against a Call

    GET /api/calls/:id/checkins

## Delete the checkins made against a Call

    DELETE /api/calls/:id/checkins

This will delete all the checkins that the logged in user has made against a Call. It is intended to provide a way of resetting the Call when the user mistakenly checks into the wrong one.
