Setup a given tap

## URL

  `/taps/{id}/setup`

## Method

  `POST`

## Data Parameters

An object with setup parameters.

| Field | Type | Optional | Description |
| - | - | - | - |
| clientId | UUID | N | The client ID this tap is associated with. |
| beerId | UUID | N | The beer type ID. |
| kegId | UUID | N | The keg type ID. |

## Success response

### Code 204 (NO CONTENT)

The tap was configured.

## Error response

### Code 401 (UNAUTHORIZED)

User not authorized to perform operation.

### Code 403 (FORBIDDEN)

Tap can't be configured.

### Code 404 (NOT FOUND)

Tap not found.

### Code 422 (UNPROCESSABLE ENTITY)

There is a problem with the entity. Returns an object describing the reason.

**Example**

```json
{
  "message": "\"cliendId\" is required",
  "details": {
      "field": "clientId",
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
