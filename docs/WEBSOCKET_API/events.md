# Events

All events described here are sent by the server, referred to as **Receive
events**. There are no **Send events**, events sent by the connected client. 

All responses follow the general format defined [earlier](./README.md#received-events).


## HELLO

Upon establishing a successfull connection.

**Response**

```json
{
    "op": 1
}
```


## USER:REL

Send when the `?relation=true` parameter is appended when fetching a user. 
Returns uncached relation information.

| field | type | description |
|-------|------|-------------|
| id | snowflake | Unique user ID |
| is_s | boolean | Is subscribed to user |
| is_f | boolean | Is friend of user |
| req_f | boolean | Requested to friend user |


## POST:STAT:SINGLE

Send when the `?statistics=true` parameter is appended when fetching a post.
Returns uncached post information.

| field | type | description |
|-------|------|-------------|
| id | snowflake | Unique post ID |
| a_id | snowflake | User ID of author |
| lks | integer | Total post likes |
| rns | integer | Total post reactions |
| is_s | boolean | Is subscribed to user |
| is_f | boolean | Is friend of user |
| req_f | boolean | Requested to friend user |
| lkd | boolean | Liked the post |
| bkd | boolean | Bookmarked the post |


## POST:STAT:MULTIPLE

This event is always advanced by two [POST:STAT:SINGLE](#poststatsingle) 
events. This event contains the rest of the posts on that same page as a list. 
The list entries are the same as for a single post statistic [response](#poststatsingle).
