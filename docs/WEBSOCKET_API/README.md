# WebSocket API

The Gluo API is built on [socket.io version 4](https://socket.io/docs/v4/server-api/).

**Base Url**
```shell
wss://gluo.xyz/socket.io/
```

## Versioning

We expose different versions of our socket API for backwards compatibility. 
Older versions will eventually depricate. It is your responsibility to keep 
your systems running when that happens. You must specify which version you are 
using in the request path like `wss://gluo.xyz/socket.io/v1`.

**API Versions**

| Version | Status |
|---------|--------|
| 1       | Available |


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

In response your app will receive a [`HELLO`](./events.md#hello) event to 
acnkowledge the connection.

The connection will not close unless a disconnect occurs, in this case you can 
simply reconnect with the current access token.


## Opcodes

| Code | Name | Description |
|------|------|-------------|
| 0    | Dispatch | A server event was dispatched, payload and event name |
| 1    | Hello | Sent after connection, no payload |


## Received events

| Field | Type | Description |
|-------|------|-------------|
| op    | integer | [Opcode](#opcodes), which indicates payload type |
| t     | string  | Event name |
| p     | Any?    | Data present when opcode is 0, format is specified per event |


**Example**

```json
{
    "op": 0,
    "t": "USER:REL",
    "p": {
        "id": "7494368590875856896",
        "is_s": true,
        "is_f": true,
        "req_f": false
    }
}
```


## Posts

In case of fetching a single post, the 
[POST:STAT:SINGLE](./events.md#poststatsingle) is emitted. When fetching a page
of posts this event is fired **twice** and then followed by a 
[POST:STAT:MUTLIPLE](./events.md#poststatmultiple) 
