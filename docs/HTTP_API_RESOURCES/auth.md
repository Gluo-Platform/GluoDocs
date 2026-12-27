# Auth

All related to the authentication of [Users](user.md#user). Bot/app clients do not use user refresh sessions, they authenticate differently.


## Token & Session Model

* **Access token:** 15 minutes bearer token. Sent in `Authorization: Bearer <access_token>`.
* **Refresh token:** Rotating session token (with 30-day session ceiling).
  * **Web clients:** Set in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie (`refresh_token`, scoped to `/auth`).
  * **Native clients (`X-Client-Platform: native`):** Returned in responses and sent in request bodies so apps can store it in OS secure storage.


## Register - Create user

{% hint icon="code" style="info" %}
**`POST`** `/auth/register`
{% endhint %}

Requires backend authorization. Creates a new user object and sends an email-verification message.

**JSON Parameters**
| field | type | description |
|-------|------|-------------|
| username | string(1:30) | Unique username |
| email | string(1:128) | Unique email address |
| password | string(8:128) | User password |
| referral? | string(10:10) | Referral ID used to register |


## Activate

{% hint icon="code" style="info" %}
**`POST`** `/auth/activate`
{% endhint %}

Requires backend authorization. Activates a newly created user account with a token sent via email and starts an authenticated session.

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

Requires backend authorization. Resends the activation email if the account exists and is unverified. Rate limits apply.

**JSON Parameters**
| field | type | description |
|-------|------|-------------|
| email | string(1:128) | Email address of user |


## Request password reset

{% hint icon="code" style="info" %}
**`POST`** `/auth/password/reset`
{% endhint %}

Requires backend authorization. Sends a reset password email under strict rate limits.

**JSON Parameters**
| field | type | description |
|-------|------|-------------|
| email | string(1:128) | Email address of user |


## Confirm & Change password Reset

{% hint icon="code" style="info" %}
**`POST`** `/auth/password/change`
{% endhint %}

Requires backend authorization. Updates the user's password, revokes all existing sessions for that user, and issues a fresh session token pair.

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

No authorization header required. Rate limits apply. Trade a password and identifier for a short-lived access token and starts a rotating refresh session (cookie for web, JSON for native).

**JSON Parameters**

| field | type | description |
|-------|------|-------------|
| identifier | string(1:128) | Username or email address |
| password | string(8:128) | Associated password |
| persist? | boolean | Session persistence flag (false by default) |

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

## Refresh session

{% hint icon="code" style="info" %}
**`POST`** `/auth/refresh`
{% endhint %}

Rotates the current refresh token and returns a new access token (and a new refresh token for native clients). Web clients must send credentials (`credentials: "include"`) so the `HttpOnly` cookie is included. Reusing an already-rotated refresh token outside the grace window revokes the entire session family and returns `401`.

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

Revokes the current session (if a valid refresh cookie or body token is present) and clears the refresh cookie.

**JSON Parameters (Native only, optional)**

| field | type | description |
|-------|------|-------------|
| refresh_token? | string | Refresh token for the session to revoke |

**Response**

```json
{
  "ok": true
}

```

## Logout all sessions

{% hint icon="code" style="info" %}
**`POST`** `/auth/logout-all`
{% endhint %}

Requires user authorization. Revokes all active sessions for the authenticated user and clears the refresh cookie.

**Response**

```json
{
  "ok": true
}
```
