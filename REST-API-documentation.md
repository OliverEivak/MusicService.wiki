# REST API documentation

Album data can be accessed from the `/albums/` endpoint and song data from the `/songs/` endpoint. Additionally all songs on an album can be found under `/albums/{id}/songs`.

## Supported REST operations

Operation | Method | Resource
--- | --- | ---
Add a song                      | `POST` | `/songs`
Get a single song               | `GET`  | `/songs/{id}`
Add an album                    | `POST` | `/albums`
Get a single album              | `GET`  | `/albums/{id}`
Get a list of songs             | `GET`  | `/songs`
Get a list of albums            | `GET`  | `/albums`
Add a song to an album          | `POST` | `/albums/{id}/addsong`
Get a list of songs on an album | `GET`  | `/albums/{id}/songs`

## Authentication
All ```GET``` methods use ```?token=qwerty``` in the path for API tokens.

All ```POST``` methods expect to receive the token with the rest of the query parameters in the message body.

## Add a song
    POST /songs
Successful creation of a song returns the same song.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**:  API token.         | qwerty
`title`     | `string`  | **Required**:  Title of the song. | Cough Syrup
`artist`    | `string`  | **Required**:  Performing artist. | Young the Giant
`year`      | `integer` | **Required**:  Year of release.   | 2011
`length`    | `integer` | **Required**:  Length in seconds. | 250
`composer`  | `string`  | Music author.                     | Young the Giant
`writer`    | `string`  | Lyrics author.                    | Young the Giant
`bpm`       | `integer` | Beats per minute.                 | 129
`publisher` | `string`  | Publisher of the song.            | Roadrunner

`year` and `length` must be > 0.

Example request:
```json
{
   "token": "qwerty",
   "title": "Cough Syrup",
   "artist": "Young the Giant",
   "year": 2011,
   "length": 250
}
```

**Response**

Name | Type | Description | Example value
--- | --- | --- | ---
`id`        | `integer` | **Required**:  Song identifier.   | 0
`title`     | `string`  | **Required**:  Title of the song. | Cough Syrup
`artist`    | `string`  | **Required**:  Performing artist. | Young the Giant
`year`      | `integer` | **Required**:  Year of release.   | 2011
`length`    | `integer` | **Required**:  Length in seconds. | 250
`composer`  | `string`  | Music author.                     | Young the Giant
`writer`    | `string`  | Lyrics author.                    | Young the Giant
`bpm`       | `integer` | Beats per minute.                 | 129
`publisher` | `string`  | Publisher of the song.            | Roadrunner

Example response:
```json
{
   "id": 0,
   "title": "Cough Syrup",
   "artist": "Young the Giant",
   "year": 2011,
   "length": 250,
   "composer": "",
   "writer": "",
   "bpm": 0,
   "publisher": ""
}
```

## Get a single song
    GET /songs/{id}
Returns the song with the specified id.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**:  API token.         | qwerty
`id`        | `integer` | **Required**:  Id of the song.    | 1

Example request:
```
GET /songs/1?token=qwerty
```

**Response**

Name | Type | Description | Example value
--- | --- | --- | ---
`id`        | `integer` | **Required**:  Song identifier.   | 1
`title`     | `string`  | **Required**:  Title of the song. | Apartment
`artist`    | `string`  | **Required**:  Performing artist. | Young the Giant
`year`      | `integer` | **Required**:  Year of release.   | 2011
`length`    | `integer` | **Required**:  Length in seconds. | 236
`composer`  | `string`  | Music author.                     | Young the Giant
`writer`    | `string`  | Lyrics author.                    | Young the Giant
`bpm`       | `integer` | Beats per minute.                 | 110
`publisher` | `string`  | Publisher of the song.            | Roadrunner

Example response:
```json
{
   "id": 1,
   "title": "Apartment",
   "artist": "Young the Giant",
   "year": 2011,
   "length": 236,
   "composer": "",
   "writer": "",
   "bpm": 110,
   "publisher": "Roadrunner records"
}
```

## Add an album
    POST /albums
Successful creation of an album returns the same album.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**:  API token.          | qwerty
`title`     | `string`  | **Required**:  Title of the album. | Bye Bye 17
`artist`    | `string`  | **Required**:  Performing artist.  | Har Mar Superstar
`year`      | `integer` | **Required**:  Year of release.    | 2013
`publisher` | `string`  | Publisher of the album.            | Cult Records
`genre`     | `string`  | Genre of the album.                | Indie & Lo-Fi

`year` must be > 0.

Example request:
```json
{
   "token": "qwerty",
   "title": "Bye Bye 17",
   "artist": "Har Mar Superstar",
   "year": 2013,
   "publisher": "Cult Records",
   "genre": ""
}
```

**Response**

Name | Type | Description | Example value
--- | --- | --- | ---
`id`        | `integer` | **Required**:  Album identifier.   | 1
`title`     | `string`  | **Required**:  Title of the album. | Bye Bye 17
`artist`    | `string`  | **Required**:  Performing artist.  | Har Mar Superstar
`year`      | `integer` | **Required**:  Year of release.    | 2013
`publisher` | `string`  | Publisher of the album.            | Cult Records
`genre`     | `string`  | Genre of the album.                | Indie & Lo-Fi
`albumSongList` | `object`  | **Required** List of songs on the album, empty at first.  |  

Example response:
```json
{
   "id": 1,
   "title": "Bye Bye 17",
   "artist": "Har Mar Superstar",
   "year": 2013,
   "publisher": "Cult Records",
   "genre": "",
   "albumSongList": {}
}
```

## Get a single album
    GET /albums/{id}
Returns the album with the specified id.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**:  API token.          | qwerty
`id`        | `integer` | **Required**:  Id of the album.    | 0

Example request:
```
GET /albums/0?token=qwerty
```

**Response**

Name | Type | Description | Example value
--- | --- | --- | ---
`id`        | `integer` | **Required**:  Album identifier.   | 0
`title`     | `string`  | **Required**:  Title of the album. | Young the Giant
`artist`    | `string`  | **Required**:  Performing artist.  | Young the Giant
`year`      | `integer` | **Required**:  Year of release.    | 2011
`publisher` | `string`  | Publisher of the album.            | Roadrunner
`genre`     | `string`  | Genre of the album.                | Indie rock
`albumSongList` | `object`  | **Required** List of songs on the album, may be empty. |

Example response:
```json
{
   "id": 0,
   "title": "Young the Giant",
   "artist": "Young the Giant",
   "year": 2011,
   "publisher": "Roadrunner Records",
   "genre": "",
   "albumSongList": {"albumSong":    [
            {
         "id": 0,
         "title": "Cough Syrup",
         "artist": "Young the Giant",
         "year": 2011,
         "length": 250,
         "composer": "",
         "writer": "",
         "bpm": 129,
         "publisher": ""
      },
            {
         "id": 1,
         "title": "Apartment",
         "artist": "Young the Giant",
         "year": 2011,
         "length": 236,
         "composer": "",
         "writer": "",
         "bpm": 110,
         "publisher": "Roadrunner records"
      }
   ]}
}
```

## Get a list of songs
    GET /songs
Returns a list of songs, allows the use of optional filters.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**:  API token.         | qwerty
`title`     | `string`  | Title of the song.                | Cough Syrup
`artist`    | `string`  | Performing artist.                | Young the Giant
`year`      | `integer` | Year of release.                  | 2011
`length`    | `integer` | Length in seconds.                | 250
`composer`  | `string`  | Music author.                     | Young the Giant
`writer`    | `string`  | Lyrics author.                    | Young the Giant
`bpm`       | `integer` | Beats per minute.                 | 129
`publisher` | `string`  | Publisher of the song.            | Roadrunner

Example request:
```
GET /songs?token=qwerty&year=2011
```

**Response**

Name | Type | Description
--- | --- | ---
`song`| `object` | An object of song.

For each `song` object:

Name | Type | Description | Example value
--- | --- | --- | ---
`id`        | `integer` | **Required**:  Song identifier.   | 0
`title`     | `string`  | **Required**:  Title of the song. | Cough Syrup
`artist`    | `string`  | **Required**:  Performing artist. | Young the Giant
`year`      | `integer` | **Required**:  Year of release.   | 2011
`length`    | `integer` | **Required**:  Length in seconds. | 250
`composer`  | `string`  | Music author.                     | Young the Giant
`writer`    | `string`  | Lyrics author.                    | Young the Giant
`bpm`       | `integer` | Beats per minute.                 | 129
`publisher` | `string`  | Publisher of the song.            | Roadrunner

Example response:
```json
{"song": [
      {
      "id": 0,
      "title": "Cough Syrup",
      "artist": "Young the Giant",
      "year": 2011,
      "length": 250,
      "composer": "",
      "writer": "",
      "bpm": 129,
      "publisher": ""
   },
      {
      "id": 1,
      "title": "Apartment",
      "artist": "Young the Giant",
      "year": 2011,
      "length": 236,
      "composer": "",
      "writer": "",
      "bpm": 110,
      "publisher": "Roadrunner records"
   }
]}
```

## Get a list of albums
    GET /albums
Returns a list of albums, allows the use of optional filters.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**:  API token.          | qwerty
`title`     | `string`  | Title of the album.                | Bye Bye 17
`artist`    | `string`  | Performing artist.                 | Har Mar Superstar
`year`      | `integer` | Year of release.                   | 2013
`publisher` | `string`  | Publisher of the album.            | Cult Records
`genre`     | `string`  | Genre of the album.                | Indie & Lo-Fi

Example request:
```
GET /albums?token=qwerty&genre=Indie
```

**Response**

Name | Type | Description
--- | --- | ---
`album`| `object` | An object of album.

For each `album` object:

Name | Type | Description | Example value
--- | --- | --- | ---
`id`        | `integer` | **Required**:  Album identifier.   | 0
`title`     | `string`  | **Required**:  Title of the album. | Bye Bye 17
`artist`    | `string`  | **Required**:  Performing artist.  | Har Mar Superstar
`year`      | `integer` | **Required**:  Year of release.    | 2013
`publisher` | `string`  | Publisher of the album.            | Cult Records
`genre`     | `string`  | Genre of the album.                | Indie & Lo-Fi
`albumSongList` | `object`  | **Required** List of songs on the album, may be empty. |

Example response:
```json
{"album": [
      {
      "id": 0,
      "title": "Young the Giant",
      "artist": "Young the Giant",
      "year": 2011,
      "publisher": "Roadrunner Records",
      "genre": "Indie rock",
      "albumSongList": {"albumSong":       [
                  {
            "id": 0,
            "title": "Cough Syrup",
            "artist": "Young the Giant",
            "year": 2011,
            "length": 250,
            "composer": "",
            "writer": "",
            "bpm": 129,
            "publisher": ""
         },
                  {
            "id": 1,
            "title": "Apartment",
            "artist": "Young the Giant",
            "year": 2011,
            "length": 236,
            "composer": "",
            "writer": "",
            "bpm": 110,
            "publisher": "Roadrunner records"
         }
      ]}
   },
      {
      "id": 1,
      "title": "Bye Bye 17",
      "artist": "Har Mar Superstar",
      "year": 2013,
      "publisher": "Cult Records",
      "genre": "Indie & Lo-Fi",
      "albumSongList": {"albumSong":       [
                  {
            "id": 2,
            "title": "Lady, You Shot Me",
            "artist": "Har Mar Superstar",
            "year": 2013,
            "length": 181,
            "composer": "",
            "writer": "",
            "bpm": 111,
            "publisher": "Cult Records"
         },
                  {
            "id": 3,
            "title": "Restless Leg",
            "artist": "Har Mar Superstar",
            "year": 2013,
            "length": 216,
            "composer": "",
            "writer": "",
            "bpm": 100,
            "publisher": "Cult Records"
         }
      ]}
   }
]}
```

## Add a song to an album
    POST /albums/{id}/addsong
Adds a song to an album and returns the added song if the operation is successful.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`   | **Required**:  API token.          | qwerty
`id`        | `integer`  | **Required**:  Album identifier.   | 1
`songId`    | `integer`  | **Required**:  Song identifier.    | 2

Example request:
```
POST /albums/1/addsong
```
```json
{
   "token": "qwerty",
   "songId": 2
}
```

**Response**

Name | Type | Description | Example value
--- | --- | --- | ---
`id`        | `integer` | **Required**:  Song identifier.   | 2
`title`     | `string`  | **Required**:  Title of the song. | Lady, You Shot Me
`artist`    | `string`  | **Required**:  Performing artist. | Har Mar Superstar
`year`      | `integer` | **Required**:  Year of release.   | 2013
`length`    | `integer` | **Required**:  Length in seconds. | 181
`composer`  | `string`  | Music author.                     | Har Mar Superstar
`writer`    | `string`  | Lyrics author.                    | Har Mar Superstar
`bpm`       | `integer` | Beats per minute.                 | 111
`publisher` | `string`  | Publisher of the song.            | Cult Records

Example response:
```json
{
   "id": 2,
   "title": "Lady, You Shot Me",
   "artist": "Har Mar Superstar",
   "year": 2013,
   "length": 181,
   "composer": "",
   "writer": "",
   "bpm": 111,
   "publisher": "Cult Records"
}
```

## Get a list of songs on an album
    GET /albums/{id}/songs
Returns a list of songs on a specified album.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**: API token.         | qwerty
`id`        | `integer` | **Required**: Album identifier.  | 0

Example request:
```
GET /albums/0/songs?token=qwerty
```

**Response**

Name | Type | Description
--- | --- | ---
`albumSong`| `object` | An object of song.

For each `albumSong` object:

Name | Type | Description | Example value
--- | --- | --- | ---
`id`        | `integer` | **Required**:  Song identifier.   | 0
`title`     | `string`  | **Required**:  Title of the song. | Cough Syrup
`artist`    | `string`  | **Required**:  Performing artist. | Young the Giant
`year`      | `integer` | **Required**:  Year of release.   | 2011
`length`    | `integer` | **Required**:  Length in seconds. | 250
`composer`  | `string`  | Music author.                     | Young the Giant
`writer`    | `string`  | Lyrics author.                    | Young the Giant
`bpm`       | `integer` | Beats per minute.                 | 129
`publisher` | `string`  | Publisher of the song.            | Roadrunner

Example response:
```json
{"albumSong": [
      {
      "id": 0,
      "title": "Cough Syrup",
      "artist": "Young the Giant",
      "year": 2011,
      "length": 250,
      "composer": "",
      "writer": "",
      "bpm": 0,
      "publisher": ""
   },
      {
      "id": 1,
      "title": "Apartment",
      "artist": "Young the Giant",
      "year": 2011,
      "length": 236,
      "composer": "",
      "writer": "",
      "bpm": 110,
      "publisher": "Roadrunner records"
   }
]}
```
