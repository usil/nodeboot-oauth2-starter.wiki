# Revoke Client Token

Revoke client token

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/client/:id/revoke`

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
  "id": 1
}
```

**type: body**

```json
{
  "revoke": false
}
```

**Request Fields Description**

| key    | value | description                  |
| ------ | ----- | ---------------------------- |
| id     | 1     | The client id                |
| revoke | false | Revoke or rectify the client |

## Response

```json
{
  "code": 200001,
  "message": "Client updated"
}
```

**Response Fields Description**

| key     | value         | description    |
| ------- | ------------- | -------------- |
| code    | 200001        | result code    |
| message | Token revoked | result message |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description                     |
| ------ | ------------------------------- |
| 500000 | Not categorized error           |
| 400000 | Invalid body                    |
| 200001 | client was revoked or rectified |
