# MusicService

This documentation describes a simple music information service. The two main objects are albums and songs, both having `id` as the unique identifier. Currently the service allows create, read and associate functions. Updating and deleting are not supported. The service has both a SOAP and REST API, with the latter basically being a wrapper for the former. This means that all operations accept and respond with the same parameters on both apis. When creating an object, the response contains the same object. An empty response to creating an object or association represents failure to complete the action.  

### REST API design
Album data can be accessed from the `/albums/` endpoint and song data from the `/songs/` endpoint. Additionally all songs on an album can be found under `/albums/{id}/songs`.