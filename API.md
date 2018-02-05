This document specifies the Kegerator REST API (v1).

## Resources and operations

### Authentication

* `POST /token` - Request an access token

### Taps

* [`GET /taps`](./API:-List-taps) - Liss taps
* [`GET /taps/{id}`](./API:-View-tap-details) - View tap details
* [`PUT /taps/{id}`](./API:-Edit-tap-details) - Edits tap details
* [`POST /taps/{id}/setup`](./API:-Setup-tap) - Setup tap

### Client

* [`GET /clients`](./API:-List-clients) - List clients

### Beer

* [`GET /beers`](./API:-List-beers) - List beers

### Kegs

* [`GET /kegs`](./API:-List-kegs) - List kegs