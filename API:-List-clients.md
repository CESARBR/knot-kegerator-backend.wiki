Lists clients.

## URL

    `/clients`

## Method

    `GET`

## Success response

### Code 200 (OK)

Returns a list containing the found client details. In case no client is found, an empty list is returned.

**Example**

```json
[
  {
    "id": "325163c5-7f5d-46a7-beb6-45e94cb73f0f",
    "name": "CESAR"
  },
  {
    "id": "3dd28356-a2bd-4a2b-ba26-22acfd2069c9",
    "name": "Impact Hub"
  },
]
```

**Specification**

Each `client` object returned in the list contains the following fields:

| Field | Type | Optional | Description |
| - | - | - | - |
| id | UUID | N | The client ID |
| name | String | N | The client name |

## Error response

### Code 401 (UNAUTHORIZED)

User not authorized to perform operation.