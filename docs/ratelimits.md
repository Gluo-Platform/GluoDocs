# Ratelimits

There are tree ratelimit brackets. For regular **Users** ratelimits should be 
unnoticeable. Secondly **Apps** mostly share their ratelimits with **Users** 
unless specified. Lastly, public available endpoints fall back to **IP** 
address and generally fall under stricter ratelimits than clients.


## Headers

[Read more](https://flask-limiter.readthedocs.io/en/stable/configuration.html#rate-limiting-headers)

| header | description |
|--------|-------------|
| X-RateLimit-Limit | The total number of requests allowed for the active window. |
| X-RateLimit-Remaining | The number of requests remaining in the active window. |
| X-RateLimit-Reset | UTC seconds since epoch when the window will be reset. |
| Retry-After | Seconds to retry after or the http date when the Rate Limit will be reset. |


## Auth

Ratelimits apply to all brackets.

| endpoint | rule | limit |
|----------|------|-------|
| /auth/register | ip | 5/minute; 20/day |
| /auth/activate | ip | 3/minute; 20/day |
| /auth/email/resend | ip | 3/minute; 20/day |
| /auth/password/reset | ip | 3/minute; 20/day |
| /auth/password/change | ip | 3/minute; 20/day |


## User settings

| endpoint | rule | limit |
|----------|------|-------|
| /user/settings/delete/cancel/<token> | ip | 5/day |
