# Overview

**Base Url**
```shell
wss://api.gluo.xyz/socketio.io/
```

## Initiate Connection

When establishing a connection you should add two keys `id` and `token` to the 
auth option of your SocketIO client. 
[Read more on socket.io](https://socket.io/docs/v4/client-options/#auth).
The value for `id` should be either `app` or `user` depending on the client 
trying to connect. The value for token should be the App token or the current 
Access token of the User.

```ts
{
    id: "app"
    token: "dig7qASJb4mEIIrgbu_ZgUlrLC2luEmCfdR0WGZupmSSbuMILekT0wSblUKM5iK9alkZ12f9zu6oVU2D_wuWHA"
}
```

In response your app will receive a [0001 (Hello)](./events.md#0001-hello) event
to acnkowledge the connection.

The connection will not close unless a disconnect occurs, in this case you can 
simply reconnect with the current access token.


## Posts

In case of fetching a single post, the 
[0003 (Single Post Statistics)](./events.md#0003-single-post-statistics) is 
emitted. When fetching a page of posts this event is fired **twice** and then
followed by a 
[0004 (Multiple Post Statistics)](./events.md#0003-multiple-post-statistics) 
