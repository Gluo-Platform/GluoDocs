# Statistics


## App Statistics

{% hint icon="code" style="success" %}
**`GET`** `/statistics/app`
{% endhint %}

Takes a required `year` and `month` parameter. Will return all statistics for
the given month of the given year.

```json
{
    "dates": ["2026-12-27T:00:00:00+00:00", "2026-12-28T:00:00:00+00:00", ...],
    "user.registered": [1, 4, ...],
    "user.verified": [1, 3, ...],
    "user.referred": [0, 0, ...],
    "post.created": [4, 6, ...],
    "post.edited": [1, 0...],
    "reaction.created": [7, 19, ...],
    "reaction.edited": [3, 8, ...]
}
```
