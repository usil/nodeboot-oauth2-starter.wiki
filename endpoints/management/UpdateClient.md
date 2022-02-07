# Update Client

Updates one client

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/client/`

**Method** : `PUT`

**Auth required** : Yes

| header key    | header value    | description                           |
| ------------- | --------------- | ------------------------------------- |
| Authorization | BEARER jwtToken | access_token generated using `/token` |

**Permissions required** : Access string 'OAUTH2_client:create'

## Request

**type: params**

```json
{
  "subjectId": 1
}
```

**type: body**

```json
{
  "name": "New Name"
}
```

**Request Fields Description**

| key       | value    | description                  |
| --------- | -------- | ---------------------------- |
| name      | New Name | The new name of the client   |
| subjectId | 1        | The subject id of the client |

## Response

```json
{
  "code": 200001,
  "message": "Client updated"
}
```

**Response Fields Description**

| key     | value      | description    |
| ------- | ---------- | -------------- |
| code    | 200001     | result code    |
| message | User added | result message |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 400001 | Subject id is invalid |
| 400000 | Invalid body          |
| 200001 | client was updated    |
