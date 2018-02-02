This document specifies the Kegerator REST API (v1).

## Resources and operations

### Authentication

* `POST /token` - Request an access token

### Taps

* `GET /taps` - Retrieve the taps
* `GET /taps/{id}` - Retrieve a tap details
* `PUT /taps/{id}` - Update a tap (includes setup)

### Client

* `GET /clients` - Retrieve the clients

### Beer

* `GET /beers` - Retrieve the beer types

### Kegs

* `GET /kegs` - Retrieve the keg types