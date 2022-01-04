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

## Server Side Events
## Join
`join` uuid [integer] -> `join_error` || `join_success` -> { status: 'join status' }
### Joins a room at ID, your client will begin to receive messages corresponding to that room. See REST API for getting uuids from names.
## Leave
`leave` null -> null
### Unsubscribe from message events.
## Live
`live` null -> { id: 1, username: 'kamaii' }
