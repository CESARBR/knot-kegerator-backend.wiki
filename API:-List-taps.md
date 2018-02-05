Lists taps.

## URL

    `/taps`

## Method

    `GET`

## Success response

### Code 200 (OK)

Returns a list containing the found tap details. In case no tap is found, an empty list is returned.

**Example**

```json
[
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
  },
  {
    "id": "da412ca4-e2c4-4475-8461-abfffabde9e5",
    "name": "Market tap",
    "waitingSetup": true
  }
]
```

**Specification**

See [here](./API:-View-tap-details#code-200-ok).

## Error response

### Code 401 (UNAUTHORIZED)

User not authorized to perform operation.