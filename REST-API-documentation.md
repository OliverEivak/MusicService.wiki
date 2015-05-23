# Add a song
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

# Get a single song
    GET /songs/{id}
Returns the song with the specified id.

**Input**

Name | Type | Description | Example value
--- | --- | --- | ---
`token`     | `string`  | **Required**:  API token.         | qwerty
`id`        | `string`  | **Required**:  Id of the song.    | 1

Example request: 
```json
{
   "token": "qwerty",
   "id": 1
}
```

**Response**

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