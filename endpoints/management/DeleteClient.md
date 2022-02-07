# Deletes an user

Deletes an user

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/client/`

**Method** : `DELETE`

**Auth required** : Yes

| header key    | header value    | description                           |
| ------------- | --------------- | ------------------------------------- |
| Authorization | BEARER jwtToken | access_token generated using `/token` |

**Permissions required** : Access string 'OAUTH2_client:delete'

## Request

**type: params**

```json
{
  "subjectId": 1
}
```

**Request Fields Description**

| key       | value | description                |
| --------- | ----- | -------------------------- |
| subjectId | 1     | the subject id of the user |

## Response

```json
{
  "code": 200001,
  "message": "Client deleted"
}
```

**Response Fields Description**

| key     | value          | description    |
| ------- | -------------- | -------------- |
| code    | 200001         | result code    |
| message | Client deleted | result message |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 200001 | Client was deleted    |
