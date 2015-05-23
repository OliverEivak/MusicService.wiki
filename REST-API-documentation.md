# Add a song
    POST /songs
**Input**

Name | Type | Description
--- | --- | ---
token     | string  | **Required**:  API token.
title     | string  | **Required**:  Title of the song. 
artist    | string  | **Required**:  Performing artist. 
year      | integer | **Required**:  Year of release. 
length    | integer | **Required**:  Length in seconds. 
composer  | string  | Music author. 
writer    | string  | Lyrics author. 
bpm       | integer | Beats per minute. 
publisher | string  | Publisher of the song. 
 
Example request: 
```json
{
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