# SocketIO API end points.

## Authorization
In order to authenticate with the KamaiiTV SocketIO API, you must first get your hands on a token, for now, create a new user and grab it from local storage in your browser. I won't care if you self bot, just don't be mean to my server.
Connecting to the server using SocketIO looks a bit like this.
***
    const params = {
      auth: {
        token: 'yourusertokenhere'
      }
    }
    const myCoolSocket = io('', params);
***
Here we are setting the authorization headers to be our token.

# Server Side Events
## Join
`join` uuid [integer] -> `join_error` || `join_success` -> { status: 'join status' }
### Joins a room at ID, your client will begin to receive messages corresponding to that room. Sends an event to join_error or join_success on success or fail See REST API for getting uuids from names.
## Leave
`leave`
### Unsubscribe from message events.
## Live
`live` -> { uuid: 1, username: 'kamaii' }
### Sends a user object when a user goes live
***
## Offline
`offline` -> { uuid: 1, username: 'kamaii' }
### Sends a user object when a user goes offline
## User Status
`user_status` -> { uuid: 1, username: 'kamaii' }
### Sends a user object when a users status changes, i.e. from online, away, live, etc.
## User Join
`user_join` => { uuid: 1, username: 'kamaii' }
### Sends a user object when a user joins the room that you are in.
## User Leave
`user_leave` => { uuid: 1, username: 'kamaii' }
### Sends a user object when a user leaves the room that you are in.
## Viewer Change
`viewer_change` => { count: 1234, streamId: 1 }
### Sends the updated view count of a stream.

