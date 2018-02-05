Lists kegs.

## URL

  `/kegs`

## Method

  `GET`

## Success response

### Code 200 (OK)

Returns a list containing the found keg details. In case no keg is found, an empty list is returned.

**Example**

```json
[
  {
    "id": "d6600558-f101-45be-bf8a-4b5aed40cf9f",
    "name": "Stainless steel",
    "weight": 10
  },
  {
    "id": "58a6168c-5676-41a0-8beb-b983764eb797",
    "name": "Rubber",
    "weight": 5
  }
]
```

**Specification**

Each `keg` object returned in the list contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The keg ID |
| name | String | N | The keg name |
| weight | Number | N | The keg weight |

## Error response

### Code 401 (UNAUTHORIZED)

User not authorized to perform operation.