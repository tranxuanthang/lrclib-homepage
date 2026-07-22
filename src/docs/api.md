# API Documentation

Welcome to the API documentation and specification of the LRCLIB's API!

This API has a generous rate limiting in place and is openly accessible to all users and applications.
There is no need for an API key or any kind of registering!

## Implementation Requirements

Please implement your client responsibly to avoid overloading the server. LRCLIB is a free service
without API keys, so it relies on clients behaving considerately.

### Header

If you are developing an application to interact with LRCLIB,
we require you to identify your client in requests. Set the `User-Agent` header with your
application's name, version, and a link to its homepage or project page or an email address.

For example:

```
LRCGET v0.2.0 (https://github.com/tranxuanthang/lrcget)
```

If modifying
`User-Agent` is not possible (for example, browser JavaScript restricts this header),
you can use `X-User-Agent` or `Lrclib-Client` as alternatives.

### Rate Limiting

When you exceed the rate limit, the server responds with `429 Too Many Requests` and
a `Retry-After` header specifying how many seconds to wait. Your client **must** honor
this header. Ignoring it and continuing to send requests may result in a temporary ban.

```json
{
  "code": 429,
  "name": "TooManyRequests",
  "message": "Rate limit exceeded"
}
```

### Request Throttling

To avoid hitting rate limits, send requests sequentially by waiting for each one to finish
before starting the next. Additionally, add a short delay between requests (200–500 ms),
especially for batch operations like scanning a full music library.

## Supported Endpoints

::api-block
#title
Get lyrics with a track's signature

#method
GET

#route
/api/get

#description
Attempt to find the best match of lyrics for the track. You must provide
the exact signature of the track, including the track title, artist name,
album name, and the track's duration in seconds.

Each time you request a new track's signature, this API will attempt to access external sources
in case the lyrics are not found in the internal database.
Therefore, the response time will vary significantly.

**Note:** The provided `duration` is crucial. LRCLIB will attempt to provide the lyrics
only when the duration matches the record in LRCLIB's database, or at least with
a difference of ±2 seconds in duration.

#### Query parameters

| Field       | Required | Type   | Description          |
| ----------- | -------- | ------ | -------------------- |
| track_name  | true     | string | Title of the track   |
| artist_name | true     | string | Name of the artist   |
| album_name  | true     | string | Name of the album    |
| duration    | true     | number | Track's duration in seconds |

#### Example request

```
GET /api/get?artist_name=Borislav+Slavov&track_name=I+Want+to+Live&album_name=Baldur%27s+Gate+3+(Original+Game+Soundtrack)&duration=233
```

#### Example response

<span class="text-green-800 dark:text-green-300">200 OK:</span>

```json
{
  "id": 3396226,
  "trackName": "I Want to Live",
  "artistName": "Borislav Slavov",
  "albumName": "Baldur's Gate 3 (Original Game Soundtrack)",
  "duration": 233,
  "instrumental": false,
  "plainLyrics": "I feel your breath upon my neck\n...The clock won't stop and this is what we get\n",
  "syncedLyrics": "[00:17.12] I feel your breath upon my neck\n...[03:20.31] The clock won't stop and this is what we get\n[03:25.72] "
}
```

<span class="text-red-800 dark:text-red-300">404 Not Found:</span>

```json
{
  "code": 404,
  "name": "TrackNotFound",
  "message": "Failed to find specified track"
}
```
::

::api-block
#title
Get lyrics by LRCLIB's ID

#method
GET

#route
/api/get/{id}

#description
Get a lyrics record by an absolute ID. ID of a lyrics record can be retrieved from other APIs, such as `/api/search` API.

#### URL parameters

| Field | Required | Type   | Description              |
| ----- | -------- | ------ | ------------------------ |
| id    | true     | number | ID of the lyrics record  |

#### Example request

```
GET /api/get/3396226
```

#### Example response

*Please see the `/api/get`'s example response.*
::

::api-block
#title
Search for lyrics records

#method
GET

#route
/api/search

#description
Search for lyrics records using keywords. This API returns an array of lyrics records
that match the specified search condition(s).

At least ONE of the two parameters, `q` OR `track_name`, must be present.

**Note:** This API currently returns a maximum of 20 results and does not support pagination.
These limitations are subject to change in the future.

#### Query parameters

| Field       | Required    | Type   | Description                                                              |
| ----------- | ----------- | ------ | ------------------------------------------------------------------------ |
| q           | conditional | string | Search for keyword present in ANY fields (track's title, artist name or album name) |
| track_name  | conditional | string | Search for keyword in track's title                                      |
| artist_name | false       | string | Search for keyword in track's artist name                                |
| album_name  | false       | string | Search for keyword in track's album name                                 |

#### Example request

Search for lyrics by using only `q` parameter:

```
GET /api/search?q=still+alive+portal
```

Search for lyrics by using multiple fields:

```
GET /api/search?track_name=22&artist_name=taylor+swift
```

#### Response

JSON array of the lyrics records with the following parameters: `id`, `trackName`, `artistName`, `albumName`,
`duration`, `instrumental`, `plainLyrics` and `syncedLyrics`.
::

::api-block
#title
Publish a new lyrics

#method
POST

#route
/api/publish

#description
**Note:** This API is experimental and subject to potential changes in the future.

Publish a new lyrics to LRCLIB database. This API can be called anonymously, and no registration is required.

If BOTH plain lyrics and synchronized lyrics are left empty, the track will be marked as instrumental.

All previous revisions of the lyrics will still be kept when publishing lyrics for a track that already has existing lyrics.

#### Obtaining the Publish Token

Every `POST /api/publish` request must include a fresh,
valid Publish Token in the `X-Publish-Token` header. Each Publish Token can only be used once.

The Publish Token consists of two parts: a `prefix` and a `nonce` concatenated with a colon (`{prefix}:{nonce}`).

To obtain a `prefix`, you need to make a request to the `POST /api/request-challenge` API.
This will provide you with a fresh prefix string and a target string.

To find a valid `nonce`, you must solve a proof-of-work cryptographic challenge
using the provided `prefix` and `target`.
For implementation examples, please refer to
[the source code of LRCGET](https://github.com/tranxuanthang/lrcget/blob/main/src-tauri/src/lrclib/challenge_solver.rs).

#### Request header

| Header name      | Required | Description                                                         |
| ---------------- | -------- | ------------------------------------------------------------------- |
| X-Publish-Token  | true     | A Publish Token that can be retrieved via solving a cryptographic challenge |

#### Request JSON body parameters

| Field        | Required | Type   | Description                     |
| ------------ | -------- | ------ | ------------------------------- |
| trackName    | true     | string | Title of the track              |
| artistName   | true     | string | Track's artist name             |
| albumName    | true     | string | Track's album name              |
| duration     | true     | number | Track's duration                |
| plainLyrics  | true     | string | Plain lyrics for the track      |
| syncedLyrics | true     | string | Synchronized lyrics for the track |

#### Response

<span class="text-green-800 dark:text-green-300">Success response: 201 Created</span>

<span class="text-red-800 dark:text-red-300">Failed response (incorrect Publish Token):</span>

```json
{
  "code": 400,
  "name": "IncorrectPublishTokenError",
  "message": "The provided publish token is incorrect"
}
```
::

::api-block
#title
Request a challenge

#method
POST

#route
/api/request-challenge

#description
**Note:** This API is experimental and subject to potential changes in the future.

Generate a pair of `prefix` and `target` strings for the cryptographic challenge.
Each challenge has an expiration time of 5 minutes.

The challenge's solution is a `nonce`, which can be used to create a Publish Token for submitting lyrics to LRCLIB.

#### Example response

```json
{
  "prefix": "VXMwW2qPfW2gkCNSl1i708NJkDghtAyU",
  "target": "000000FF00000000000000000000000000000000000000000000000000000000"
}
```
::
