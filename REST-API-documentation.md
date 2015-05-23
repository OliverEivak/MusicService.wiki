# REST API documentation
 
# Add a song
  POST /songs
Input
Name | Type | Description
--- | ---| ---
token     | string  | **Required: ** API token.
title     | string  | **Required: ** Title of the song. 
artist    | string  | **Required: ** Performing artist. 
year      | integer | **Required: ** Year of release. 
length    | integer | **Required: ** Length in seconds. 
composer  | string  | Music author. 
writer    | string  | Lyrics author. 
bpm       | integer | Beats per minute. 
publisher | string  | Publisher of the song. 
 
Other stuff here. 