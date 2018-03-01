Edit details of a given tap.

## URL

  `/taps/{id}`

## Method

  `PUT`

## Data Parameters

An object describing the tap.

| Parameter | Type | Optional | Description |
| - | - | - | - |
| name | String | N | The tap name |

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

See [here](./API:-View-tap-details#code-200-ok).

### Code 304 (NOT MODIFIED)

The operation didn't modify the tap.

## Error response

### Code 401 (UNAUTHORIZED)

User not authorized to perform operation.

### Code 404 (NOT FOUND)

Tap not found.

### Code 422 (UNPROCESSABLE ENTITY)

There is a problem with the entity. Returns an object describing the reason.

**Example**

```json
{
  "message": "\"name\" is required",
  "details": {
      "field": "name",
      "code": "invalid"
  }
}
```

**Specification**

The top-level object contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| message | String | N | A human readable message describing the error. |
| details | Object | N | The details that allow the requester to understand what is wrong. |

The `details` object contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| field | String | N | The field that caused the error. |
| code | String | N | A code for the error. |

The `code` can be:

| Code | Description |
| - | - |
| invalid | The field is not in a valid format or is empty. |
| missing | The entity pointed the the field doesn't exist. |
