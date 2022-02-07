# Deletes a part

Deletes a part

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/part/:id`

**Method** : `DELETE`

**Auth required** : Yes

| header key    | header value    | description                           |
| ------------- | --------------- | ------------------------------------- |
| Authorization | BEARER jwtToken | access_token generated using `/token` |

**Permissions required** : Access string 'OAUTH2_application:delete'

## Request

**type: params**

```json
{
  "id": 1
}
```

**Request Fields Description**

| key | value | description        |
| --- | ----- | ------------------ |
| id  | 1     | the id of the part |

## Response

```json
{
  "code": 200001,
  "message": "Part deleted"
}
```

**Response Fields Description**

| key     | value        | description    |
| ------- | ------------ | -------------- |
| code    | 200001       | result code    |
| message | Part deleted | result message |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 200001 | Part was deleted      |
