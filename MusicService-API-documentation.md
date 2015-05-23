# MusicService

This documentation describes a simple music information service. The two main objects are albums and songs, both having `id` as the unique identifier. Currently the service allows create, read and associate functions. Updating and deleting are not supported. The service has both a SOAP and REST API, with the latter basically being a wrapper for the former. This means that all operations accept and respond with the same parameters on both apis. When creating an object, the response contains the same object. An empty response to creating an object or association represents failure to complete the action.  

# SOAP API documentation

## Supported SOAP operations

Description | Name | Request | Response
--- | --- | --- | ---
Add a song                      | `addSong`          | `addSongRequest`           | `addSongResponse`
Get a single song               | `getSong`          | `getSongRequest`           | `getSongResponse`
Add an album                    | `addAlbum`         | `addAlbumRequest`          | `addAlbumResponse`
Get a single album              | `getAlbum`         | `getAlbumRequest`          | `getAlbumResponse`
Get a list of songs             | `getSongList`      | `getSongListRequest`       | `getSongListResponse`
Get a list of albums            | `getAlbumList`     | `getAlbumListRequest`      | `getAlbumListResponse`
Add a song to an album          | `addAlbumSong`     | `addAlbumSongRequest`      | `addAlbumSongResponse`
Get a list of songs on an album | `getAlbumSongList` | `getAlbumSongListRequest`  | `getAlbumSongListResponse` 

## Authentication
An API token is required for all operations.

## Add a song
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
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ms="ms">
   <soapenv:Header/>
   <soapenv:Body>
      <ms:addSongRequest>
         <ms:token>qwerty</ms:token>
         <ms:title>Cough Syrup</ms:title>
         <ms:artist>Young the Giant</ms:artist>
         <ms:year>2011</ms:year>
         <ms:length>250</ms:length>
         <!--Optional:-->
         <ms:composer></ms:composer>
         <!--Optional:-->
         <ms:writer></ms:writer>
         <!--Optional:-->
         <ms:bpm></ms:bpm>
         <!--Optional:-->
         <ms:publisher></ms:publisher>
      </ms:addSongRequest>
   </soapenv:Body>
</soapenv:Envelope>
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
```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <S:Body>
      <addSongResponse xmlns="ms">
         <id>0</id>
         <title>Cough Syrup</title>
         <artist>Young the Giant</artist>
         <year>2011</year>
         <length>250</length>
         <composer/>
         <writer/>
         <bpm>0</bpm>
         <publisher/>
      </addSongResponse>
   </S:Body>
</S:Envelope>
```

## Get a single song
Returns the song with the specified id.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**:  API token.         | qwerty
`id`        | `integer` | **Required**:  Id of the song.    | 1

Example request:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ms="ms">
   <soapenv:Header/>
   <soapenv:Body>
      <ms:getSongRequest>
         <ms:token>qwerty</ms:token>
         <ms:id>1</ms:id>
      </ms:getSongRequest>
   </soapenv:Body>
</soapenv:Envelope>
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
```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <S:Body>
      <getSongResponse xmlns="ms">
         <id>1</id>
         <title>Apartment</title>
         <artist>Young the Giant</artist>
         <year>2011</year>
         <length>236</length>
         <composer/>
         <writer/>
         <bpm>110</bpm>
         <publisher>Roadrunner records</publisher>
      </getSongResponse>
   </S:Body>
</S:Envelope>
```

## Add an album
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
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ms="ms">
   <soapenv:Header/>
   <soapenv:Body>
      <ms:addAlbumRequest>
         <ms:token>qwerty</ms:token>
         <ms:title>Bye Bye 17t</ms:title>
         <ms:artist>Har Mar Superstar</ms:artist>
         <ms:year>2013</ms:year>
         <ms:publisher>Cult Records</ms:publisher>
         <!--Optional:-->
         <ms:genre>Indie &amp; Lo-Fi</ms:genre>
      </ms:addAlbumRequest>
   </soapenv:Body>
</soapenv:Envelope>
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
```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <S:Body>
      <addAlbumResponse xmlns="ms">
         <id>1</id>
         <title>Bye Bye 17t</title>
         <artist>Har Mar Superstar</artist>
         <year>2013</year>
         <publisher>Cult Records</publisher>
         <genre>Indie &amp; Lo-Fi</genre>
         <albumSongList/>
      </addAlbumResponse>
   </S:Body>
</S:Envelope>
```

## Get a single album
Returns the album with the specified id.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**:  API token.          | qwerty
`id`        | `integer` | **Required**:  Id of the album.    | 0

Example request:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ms="ms">
   <soapenv:Header/>
   <soapenv:Body>
      <ms:getAlbumRequest>
         <ms:token>qwerty</ms:token>
         <ms:id>0</ms:id>
      </ms:getAlbumRequest>
   </soapenv:Body>
</soapenv:Envelope>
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
```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <S:Body>
      <getAlbumResponse xmlns="ms">
         <id>0</id>
         <title>Young the Giant</title>
         <artist>Young the Giant</artist>
         <year>2011</year>
         <publisher>Roadrunner Records</publisher>
         <genre/>
         <albumSongList>
            <albumSong>
               <id>0</id>
               <title>Cough Syrup</title>
               <artist>Young the Giant</artist>
               <year>2011</year>
               <length>250</length>
               <composer/>
               <writer/>
               <bpm>0</bpm>
               <publisher/>
            </albumSong>
            <albumSong>
               <id>1</id>
               <title>Apartment</title>
               <artist>Young the Giant</artist>
               <year>2011</year>
               <length>236</length>
               <composer/>
               <writer/>
               <bpm>110</bpm>
               <publisher>Roadrunner records</publisher>
            </albumSong>
         </albumSongList>
      </getAlbumResponse>
   </S:Body>
</S:Envelope>
```

## Get a list of songs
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
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ms="ms">
   <soapenv:Header/>
   <soapenv:Body>
      <ms:getSongListRequest>
         <ms:token>super</ms:token>
         <!--Optional:-->
         <ms:title></ms:title>
         <!--Optional:-->
         <ms:artist></ms:artist>
         <!--Optional:-->
         <ms:year>2011</ms:year>
         <!--Optional:-->
         <ms:length></ms:length>
         <!--Optional:-->
         <ms:composer></ms:composer>
         <!--Optional:-->
         <ms:writer></ms:writer>
         <!--Optional:-->
         <ms:bpm></ms:bpm>
         <!--Optional:-->
         <ms:publisher></ms:publisher>
      </ms:getSongListRequest>
   </soapenv:Body>
</soapenv:Envelope>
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
```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <S:Body>
      <getSongListResponse xmlns="ms">
         <song>
            <id>0</id>
            <title>Cough Syrup</title>
            <artist>Young the Giant</artist>
            <year>2011</year>
            <length>250</length>
            <composer/>
            <writer/>
            <bpm>0</bpm>
            <publisher/>
         </song>
         <song>
            <id>1</id>
            <title>Apartment</title>
            <artist>Young the Giant</artist>
            <year>2011</year>
            <length>236</length>
            <composer/>
            <writer/>
            <bpm>110</bpm>
            <publisher>Roadrunner records</publisher>
         </song>
      </getSongListResponse>
   </S:Body>
</S:Envelope>
```

## Get a list of albums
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
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ms="ms">
   <soapenv:Header/>
   <soapenv:Body>
      <ms:getAlbumListRequest>
         <ms:token>qwerty</ms:token>
         <!--Optional:-->
         <ms:title></ms:title>
         <!--Optional:-->
         <ms:artist></ms:artist>
         <!--Optional:-->
         <ms:year></ms:year>
         <!--Optional:-->
         <ms:publisher></ms:publisher>
         <!--Optional:-->
         <ms:genre>Indie</ms:genre>
      </ms:getAlbumListRequest>
   </soapenv:Body>
</soapenv:Envelope>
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
```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <S:Body>
      <getAlbumListResponse xmlns="ms">
         <album>
            <id>0</id>
            <title>Young the Giant</title>
            <artist>Young the Giant</artist>
            <year>2011</year>
            <publisher>Roadrunner Records</publisher>
            <genre/>
            <albumSongList>
               <albumSong>
                  <id>0</id>
                  <title>Cough Syrup</title>
                  <artist>Young the Giant</artist>
                  <year>2011</year>
                  <length>250</length>
                  <composer/>
                  <writer/>
                  <bpm>0</bpm>
                  <publisher/>
               </albumSong>
               <albumSong>
                  <id>1</id>
                  <title>Apartment</title>
                  <artist>Young the Giant</artist>
                  <year>2011</year>
                  <length>236</length>
                  <composer/>
                  <writer/>
                  <bpm>110</bpm>
                  <publisher>Roadrunner records</publisher>
               </albumSong>
            </albumSongList>
         </album>
         <album>
            <id>1</id>
            <title>Bye Bye 17</title>
            <artist>Har Mar Superstar</artist>
            <year>2013</year>
            <publisher>Cult Records</publisher>
            <genre>Indie &amp; Lo-Fi</genre>
            <albumSongList>
               <albumSong>
                  <id>2</id>
                  <title>Lady, You Shot Me</title>
                  <artist>Har Mar Superstar</artist>
                  <year>2013</year>
                  <length>181</length>
                  <composer/>
                  <writer/>
                  <bpm>111</bpm>
                  <publisher>Cult Records</publisher>
               </albumSong>
               <albumSong>
                  <id>3</id>
                  <title>Restless Leg</title>
                  <artist>Har Mar Superstar</artist>
                  <year>2013</year>
                  <length>216</length>
                  <composer/>
                  <writer/>
                  <bpm>100</bpm>
                  <publisher>Cult Records</publisher>
               </albumSong>
            </albumSongList>
         </album>
      </getAlbumListResponse>
   </S:Body>
</S:Envelope>
```

## Add a song to an album
Adds a song to an album and returns the added song if the operation is successful.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`   | **Required**:  API token.          | qwerty
`id`        | `integer`  | **Required**:  Album identifier.   | 1
`songId`    | `integer`  | **Required**:  Song identifier.    | 2

Example request:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ms="ms">
   <soapenv:Header/>
   <soapenv:Body>
      <ms:addAlbumSongRequest>
         <ms:token>qwerty</ms:token>
         <ms:albumId>1</ms:albumId>
         <ms:songId>2</ms:songId>
      </ms:addAlbumSongRequest>
   </soapenv:Body>
</soapenv:Envelope>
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
```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <S:Body>
      <addAlbumSongResponse xmlns="ms">
         <id>2</id>
         <title>Lady, You Shot Me</title>
         <artist>Har Mar Superstar</artist>
         <year>2013</year>
         <length>181</length>
         <composer/>
         <writer/>
         <bpm>111</bpm>
         <publisher>Cult Records</publisher>
      </addAlbumSongResponse>
   </S:Body>
</S:Envelope>
```

## Get a list of songs on an album
Returns a list of songs on a specified album.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**: API token.         | qwerty
`id`        | `integer` | **Required**: Album identifier.  | 0

Example request:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ms="ms">
   <soapenv:Header/>
   <soapenv:Body>
      <ms:getAlbumSongListRequest>
         <ms:token>qwerty</ms:token>
         <ms:albumId>0</ms:albumId>
      </ms:getAlbumSongListRequest>
   </soapenv:Body>
</soapenv:Envelope>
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
```xml
<S:Envelope xmlns:S="http://schemas.xmlsoap.org/soap/envelope/">
   <S:Body>
      <getAlbumSongListResponse xmlns="ms">
         <albumSong>
            <id>0</id>
            <title>Cough Syrup</title>
            <artist>Young the Giant</artist>
            <year>2011</year>
            <length>250</length>
            <composer/>
            <writer/>
            <bpm>0</bpm>
            <publisher/>
         </albumSong>
         <albumSong>
            <id>1</id>
            <title>Apartment</title>
            <artist>Young the Giant</artist>
            <year>2011</year>
            <length>236</length>
            <composer/>
            <writer/>
            <bpm>110</bpm>
            <publisher>Roadrunner records</publisher>
         </albumSong>
      </getAlbumSongListResponse>
   </S:Body>
</S:Envelope>
```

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
