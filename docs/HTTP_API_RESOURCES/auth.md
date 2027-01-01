# Auth

All related to the authentication of [Users](user.md#user). Bot/app clients
do not use user refresh sessions, they authenticate differently.

All endpoints listed on this page are <u>not</u> prefixed by an API version.
Base url

```bash
https://gluo.xyz/api/
```


## Token & Session Model

* **Access token:** 15 minutes bearer token. Sent in 
`Authorization: Bearer <access_token>`.
* **Refresh token:** Rotating session token.
  * **Web clients:** Set in an `HttpOnly`, `Secure`, `SameSite=Strict` cookie 
  (`refresh_token`, scoped to `/api/auth`). A same origin (https://gluo.xyz) only 
  CORS policy is also in place.
  * **Native clients (`X-Client-Platform: native`):** Returned in responses and 
  sent in request bodies so apps can store it in OS secure storage.


## Register - Create user

{% hint icon="code" style="info" %}
**`POST`** `/auth/register`
{% endhint %}

Creates a new user object and sends an email-verification message. Email 
addresses or the email provider may be blacklisted, in both cases creation will
fail with code 4007.

Besides strict ratelimits this endpoint also has cooldowns. Every time a 
request leads to an error, the IP address and possible used email will receive
increasingly longer timeouts. 

This endpoint also requires a cloudflare turnstile client-side token which will
be validated on the server.

Upon successfull registration an email will be sent, it will contain the link
`https://gluo.xyz/activate/<token>`.

**JSON Parameters**
| field | type | description |
|-------|------|-------------|
| username | string(1:30) | Unique username |
| email | string(1:128) | Unique email address |
| password | string(8:128) | User password |
| timezone | string(1:64) | IANA Timezone string |
| referral? | string(10:10) | Referral ID used to register |
| token | string(1:2048) | Cloudflare turnstile token |

**Response**

Returns a success message with status code 2001.


## Activate

{% hint icon="code" style="info" %}
**`POST`** `/auth/activate`
{% endhint %}

Activates a newly created user account with a token sent via email and starts 
an authenticated session.

**JSON Parameters**
| field | type | description |
|-------|------|-------------|
| token | string(86:256) | Authentication token sent to the user over email |

**Response (Web)**
```json
{
  "access_token": "at_...",
  "token_type": "bearer",
  "expires_at": "2026-12-27T17:11:00+00:00"
}

```

**Response (Native — `X-Client-Platform: native`)**

```json
{
  "access_token": "at_...",
  "token_type": "bearer",
  "expires_at": "2026-12-27T17:11:00+00:00",
  "refresh_token": "rt_...",
  "refresh_expires_at": "2026-01-26T16:56:00+00:00"
}

```

## Resend activation email

{% hint icon="code" style="info" %}
**`POST`** `/auth/email/resend`
{% endhint %}

Resends the activation email if the account exists and is unverified. Rate 
limits apply. Anti-enumeration applies to this endpoint, for that reason even 
upon failure, a success response is returned. Only one request should be made 
per 60 seconds.

This endpoint also requires a cloudflare turnstile client-side token which will
be validated on the server.

When succesful an email will be sent, it will contain the link
`https://gluo.xyz/activate/<token>`.

**JSON Parameters**
| field | type | description |
|-------|------|-------------|
| email | string(1:128) | Email address of user |
| token | string(1:2048) | Cloudflare turnstile token |

Returns a success message with status code 2001.


## Request password reset

{% hint icon="code" style="info" %}
**`POST`** `/auth/password/reset`
{% endhint %}

Sends a reset password email under strict rate limits. Anti-enumeration applies 
to this endpoint, for that reason even upon failure, a success response is 
returned. The email will contain the link 
`https://gluo.xyz/password/change/<token>`.

This endpoint also requires a cloudflare turnstile client-side token which will
be validated on the server.

**JSON Parameters**
| field | type | description |
|-------|------|-------------|
| email | string(1:128) | Email address of user |
| token | string(1:2048) | Cloudflare turnstile token |

Returns a success message with status code 2002.


## Confirm & Change password Reset

{% hint icon="code" style="info" %}
**`POST`** `/auth/password/change`
{% endhint %}

Updates the user's password, revokes all existing sessions for that user, and 
issues a fresh session token pair.

**JSON Parameters**
| field | type | description |
|-------|------|-------------|
| token | string(86:256) | Authentication token sent to the user over email |
| password | string(8:128) | New user password |

**Response (Web)**

```json
{
  "access_token": "at_...",
  "token_type": "bearer",
  "expires_at": "2026-12-27T17:11:00+00:00"
}

```

## Login

{% hint icon="code" style="info" %}
**`POST`** `/auth/login`
{% endhint %}

Rate limits apply. Trade a password and identifier for a short-lived access 
token and starts a rotating refresh session (cookie for web, JSON for native). 
Extended sessions last for 90 days opposed to the default of 14. Unverified 
accounts trying to log in will be hit with error code 4013.

**JSON Parameters**

| field | type | description |
|-------|------|-------------|
| identifier | string(1:128) | Username or email address |
| password | string(8:128) | Associated password |
| extended? | boolean | Extended session flag (false by default) |

**Response (Web)**

```json
{
  "access_token": "at_...",
  "token_type": "bearer",
  "expires_at": "2026-12-27T17:11:00+00:00"
}

```

**Response (Native — `X-Client-Platform: native`)**

```json
{
  "access_token": "at_...",
  "token_type": "bearer",
  "expires_at": "2026-12-27T17:11:00+00:00",
  "refresh_token": "rt_...",
  "refresh_expires_at": "2027-01-26T16:56:00+00:00"
}

```

## Refresh session

{% hint icon="code" style="info" %}
**`POST`** `/auth/refresh`
{% endhint %}

Rotates the current refresh token and returns a new access token (and a new 
refresh token for native clients). Web clients must send credentials 
(`credentials: "include"`) so the `HttpOnly` cookie is included. 

Upon failure the endpoint will return a 401 general error response, code 4024, 
with the message detailing the specific reason of failure. This can be one of 
"invalid", "expired" and "reuse_detected". In the case of "reuse_detected" or 
"expired" the session is revoked. If the client is disabled all sessions are 
revoked.

**JSON Parameters (Native only, if not using cookie)**

| field | type | description |
|-------|------|-------------|
| refresh_token? | string | Current refresh token |

**Response (Web)**

```json
{
  "access_token": "at_...",
  "token_type": "bearer",
  "expires_at": "2026-12-27T17:26:00+00:00"
}

```

## Logout

{% hint icon="code" style="info" %}
**`POST`** `/auth/logout`
{% endhint %}

Revokes the current session (if a valid refresh cookie or token is present) and
clears the refresh cookie. Also closes the socket connection.

**JSON Parameters (Native only, optional)**

| field | type | description |
|-------|------|-------------|
| refresh_token? | string | Refresh token for the session to revoke |

**Response**

Returns no content (204) upon success.


## Logout all sessions

{% hint icon="code" style="info" %}
**`POST`** `/auth/logout-all`
{% endhint %}

Requires user authorization. Revokes all active sessions for the authenticated 
user and clears the refresh cookie. Also closes all open socket connections for
this client.

**Response**

Returns no content (204) upon success.
