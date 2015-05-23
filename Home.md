# MusicService

This documentation describes a simple music information service. The two main objects are albums and songs. Currently the service allows create, read and associate functions. Updating and deleting are not supported. The service has both a SOAP and REST API, with the latter basically being a wrapper for the former. 

# REST API design
Album data can be accessed from the `/albums/` endpoint and song data from the `/songs/` endpoint. Additionally all songs on an album can be found under `/albums/{id}/songs`.