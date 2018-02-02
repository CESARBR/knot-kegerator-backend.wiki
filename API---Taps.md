Used to perform tap management: view and change tap information, perform tap setup and associate with clients.

## View tap details

Returns details of a given tap.

* **URL**

    `/taps/{id}`

* **Method**

    `GET`

* **URL Parameters**

| Parameter | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The tap ID (same as the URL parameter) |

* **Success response (200)**

Returns an object containing the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The tap ID (same as the URL parameter) |
| name | String | N | The tap friendly name |
| waitingSetup | Boolean | N | Whether the tap is waiting setup |
| setup | Object | Y | The current tap setup (when `waitingSetup` is `false`) |
| volume | Number | Y | The remaining beer volume in the keg (when `waitingSetup` if `false`) |

The `setup` object contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| client | Object | N | The client this tap is associated with |
| beer | Object | N | The beer type |
| keg | Object | N | The keg type |

The `client` object contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The client ID |
| name | String | N | The client name |

The `beer` object contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The beer ID |
| name | String | N | The beer name |

The `keg` object contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The keg ID |
| name | String | N | The keg name |
| weight | Number | N | The keg weight |
