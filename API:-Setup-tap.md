Setup a given tap

## URL

    `/taps/{id}/setup`

## Method

    `POST`

## Data Parameters

An object with setup parameters.

| Field | Type | Optional | Description |
| - | - | - | - |
| clientId | UUID | N | The client ID this tap is associated with |
| beerId | UUID | N | The beer type ID |
| kegId | UUID | N | The keg type ID |

## Success response

### Code 204 (NO CONTENT)

The tap was configured.

## Error response

### Code 401 (UNAUTHORIZED)

Returns an object describing the reason.

**Example**

```json
{
  "error": "Unauthorized"
}
```

### Code 403 (FORBIDDEN)

Tap can't be configured.

### Code 404 (NOT FOUND)

Tap not found.

### Code 422 (UNPROCESSABLE ENTITY)

There is a problem with the entity. Returns an object describing the reason.

**Example**

```json
{
  "error": "\"cliendId\" is required"
}
```