# Get Roles

Gets the roles paginated

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/role/`

**Method** : `GET`

**Auth required** : Yes

| header key    | header value    | description                           |
| ------------- | --------------- | ------------------------------------- |
| Authorization | BEARER jwtToken | access_token generated using `/token` |

**Permissions required** : Access string 'OAUTH2_role:select'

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
| itemsPerPage | 5     | role per page         |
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
        "identifier": "Role Identifier",
        "parts": [
          {
            "id": 1,
            "applicationPartName": "somePart",
            "allowed": [{ "allowed": "*", "id": 1 }]
          }
        ]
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
| content      | Object               | the role select pagination    |
| pageIndex    | 0                    | the page position index       |
| itemsPerPage | 5                    | roles per page                |
| totalItems   | 1                    | total roles                   |
| totalPages   | 1                    | total pages of the pagination |
| items        | Array of role object | The list of roles             |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 200001 | roles were selected   |
