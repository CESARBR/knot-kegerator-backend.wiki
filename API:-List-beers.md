Lists beers.

## URL

  `/beers`

## Method

  `GET`

## Success response

### Code 200 (OK)

Returns a list containing the found beer details. In case no beer is found, an empty list is returned.

**Example**

```json
[
  {
    "id": "1fb78cbb-5fc1-46fd-80e5-cf541b905324",
    "name": "Capunga American Pale Ale",
    "brand": "Capunga",
    "style": "American Pale Ale"
  },
  {
    "id": "ce47b845-80bf-4f1f-b939-0fe5bc271024",
    "name": "Capunga American Lager",
    "brand": "Capunga",
    "style": "American Premium Lager"
  },
]
```

**Specification**

Each `beer` object returned in the list contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The beer ID |
| name | String | N | The beer name |
| brand | String | N | The beer brand |
| style | String | N | The beer style |

## Error response

### Code 401 (UNAUTHORIZED)

User not authorized to perform operation.