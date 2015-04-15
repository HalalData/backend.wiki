* [Authentication](#authentication)
* [Endpoints](#endpoints)
  * [Get recent venues](#get-recent-venues)
  * [Get a single venue](#get-a-single-venue)

<a name="authentication"></a>
# Authentication

Describe authentication mechanism here, TBD.

<a name="endpoints"></a>
# Endpoints

<a name="get-recent-venues"></a>
## Get recent venues

This returns recent venues.

```
GET /v1/venues/recent
```

### Response
```
[
	{
		"id": 1,
		"name":"Venue #1"
	},
	{
		"id": 2,
		"name":"Venue #2"
	},
	...
]
```

<a name="get-a-single-venue"></a>
## Get a single venue

```
GET /v1/venues/:venue_id
```

### Response

```
{
	"id": 1,
	"name":"Venue #1"
}
```

