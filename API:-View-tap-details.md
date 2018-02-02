Returns details of a given tap.

## URL

    `/taps/{id}`

## Method

    `GET`

## URL Parameters

| Parameter | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The tap ID (same as the URL parameter) |

## Success response

### Code 200 (OK)

Returns an object containing the tap details.

**Example**

```json
{
  "id": "7bfe7203-2617-4590-bfac-8d48923fbf01",
  "name": "Office tap",
  "waitingSetup": false,
  "setup": {
    "client": {
      "id": "325163c5-7f5d-46a7-beb6-45e94cb73f0f",
      "name": "CESAR"
    },
    "beer": {
      "id": "1fb78cbb-5fc1-46fd-80e5-cf541b905324",
      "name": "Capunga American Pale Ale",
      "brand": "Capunga",
      "style": "American Pale Ale"
    },
    "keg": {
      "id": "d6600558-f101-45be-bf8a-4b5aed40cf9f",
      "name": "Stainless steel",
      "weight": 10
    }
  },
  "volume": 10.5
}
```

**Specification**

The top-level object contains the following fields:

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
| brand | String | N | The beer brand |
| style | String | N | The beer style |

The `keg` object contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The keg ID |
| name | String | N | The keg name |
| weight | Number | N | The keg weight |

## Error response

### Code 401 (UNAUTHORIZED)

Returns an object describing the reason.

**Example**

```json
{
  "error": "Unauthorized"
}
```

### Code 404 (NOT FOUND)

Tap not found.