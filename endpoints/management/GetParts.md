# Get Parts

Gets the parts paginated

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/part/`

**Method** : `GET`

**Auth required** : Yes

| header key    | header value    | description                           |
| ------------- | --------------- | ------------------------------------- |
| Authorization | BEARER jwtToken | access_token generated using `/token` |

**Permissions required** : Access string 'OAUTH2_application:select'

## Request

**type: query**

```json
{
  "itemsPerPage": 5,
  "pageIndex": 0,
  "order": "desc"
}
```

**Request Fields Description**

| key          | value | description           |
| ------------ | ----- | --------------------- |
| itemsPerPage | 5     | part per page         |
| pageIndex    | 0     | pagination page index |
| order        | desc  | pagination order      |

## Response

```json
{
  "code": 200000,
  "message": "Select completed",
  "content": {
    "items": [
      {
        "id": 1,
        "applicationPartName": "somePart",
        "allowed": [{ "allowed": "*", "id": 1 }]
      }
    ],
    "pageIndex": 0,
    "itemsPerPage": 5,
    "totalItems": 1,
    "totalPages": 1
  }
}
```

**Response Fields Description**

| key          | value                | description                   |
| ------------ | -------------------- | ----------------------------- |
| code         | 200000               | result code                   |
| message      | Select completed     | result message                |
| content      | Object               | the parts select pagination   |
| pageIndex    | 0                    | the page position index       |
| itemsPerPage | 5                    | parts per page                |
| totalItems   | 1                    | total parts                   |
| totalPages   | 1                    | total pages of the pagination |
| items        | Array of part object | The list of parts             |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 200001 | parts were selected   |
