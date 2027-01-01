# Gluo API Reference

Official developer API documentation for the Gluo API. Alongside query-able 
endpoints, this reference also contains endpoints that are limited to Users 
or limited to internal use only. All generally available endpoints are listed
[here](./general_endpoints.md).

**Base url**
```shell
https://gluo.xyz/api
```


## API Versioning

We expose different versions of our API for backwards compatibility. Older 
versions will eventually depricate. It is your responsibility to keep your 
systems running when that happens. You must specify which version you are using 
in the request path like `https://gluo.xyz/api/v1`. All auth endpoints are do
not follow the versioning scheme and are available directly under 
`https://gluo.xyz/api/auth`.

**API Versions**

| Version | Status |
|---------|--------|
| 1       | Available |


## Error messages

The root key `error` is one of "Authorization Error", "Validation Error", 
"Parameter Error", "State Error", "Ratelimit" or "Internal Server Error".

**Field error**
```json
{
    "error": "Validation Error",
    "details": [
        {
            "field": "email_address",
            "message": "Email address already exists.",
            "code": 4006
        }
    ]
}
```

**General error**
```json
{
    "error": "Validation Error",
    "details": [
        {
            "message": "No body was provided",
            "code": 4004
        }
    ]
}
```

_REMOVE: Assume the above format under all conditions, when errors returned by
certain endpoints do not follow format that is a bug on the API SIDE. Report 
this it can be fixed._


## Success messages

Generally success messages (static responses) are structured as follows.

```json
{
    "message": "Verification email has been sent.",
    "code": 2001
}
```


## Authentication

Authenticating with the Gluo API can be done in two ways:

1. Using a User token gained by a login request 
2. Using a App token avaible through our [developer program](https://gluo.xyz/developers)

**Example User Authorization Header**
```shell
Authorization: Bearer dig7qASJb4mEIIrgbu_ZgUlrLC2luEmCfdR0WGZupmSSbuMILekT0wSblUKM5iK9alkZ12f9zu6oVU2D_wuWHA
```

**Example App Authorization Header**
```shell
Authorization: App dig7qASJb4mEIIrgbu_ZgUlrLC2luEmCfdR0WGZupmSSbuMILekT0wSblUKM5iK9alkZ12f9zu6oVU2D_wuWHA
```


## Nullable and Optional Resource fields

This API will describe returned objects and request bodies. These are 
represented by tables of fields using the expected name. Some fields are 
optional or nullable. The used syntax for the documentation is as follows
| Field | Type | Description |
|-------|------|-------------|
| field | string | Required string field |
| field? | string | Optional string field |
| field | string? | Nullable string field |
| field? | string? | Optional and nullable string field |


## HTTP API

**Content-Type**

Clients must provide a valid `Content-Type` header. Gluo will only accept 
`application/json`.

**Rate limiting**

Ratelimiting applies to all endpoints. Standard ratelimit headers are present
to all respones. Read more [here](./ratelimits.md).

**Pagination**

The amount of objects returned by paginated endpoints is not configureable. To
fetch a specific page append the `?page={page}` query parameter. Paginated 
pages are structured as follows.

```json
{
    "items": [...],
    "next_page": true
}
```


## WebSocket API

The WebSocket API is used for mainting consistent state between client and 
server. This is used for receiving real-time events that the client can track
to update local state. For opening a WebSocket connection read more 
[here](./WEBSOCKET_API/README.md).


## Media

**Base url**
```shell
https://cdn.gluo.xyz/
```

Media in Gluo is stored on a separate CDN. Access to the resources can only be
done with signed access-urls. These are returned by relevant API requests (post
object contains a signed url, etc...). Extension and file formats are all 
handled by this service and provided to you through the API. For uploading and
retreiving media, read more [here](./media.md#uploading-media)


## App SDK

App clients are a special type of client that can attach 
[App Instances](./HTTP_API_RESOURCES/post.md#app-instance) to 
posts, or create regular posts by a 3rd party through our API. Learn more about
Apps [here](./HTTP_API_RESOURCES/app.md) and how to work with App Instances 
[here](./APPS/README.md).
