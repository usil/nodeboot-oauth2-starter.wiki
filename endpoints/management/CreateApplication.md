# Create Application

Creates an application

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/application/`

**Method** : `POST`

**Auth required** : Yes

| header key    | header value    | description                           |
| ------------- | --------------- | ------------------------------------- |
| Authorization | BEARER jwtToken | access_token generated using `/token` |

**Permissions required** : Access string 'OAUTH2_application:create'

## Request

**type: body**

```json
{
  "identifier": "otherApplication"
}
```

**Request Fields Description**

| key        | value            | description                |
| ---------- | ---------------- | -------------------------- |
| identifier | otherApplication | The application identifier |

## Response

```json
{
  "code": 200001,
  "message": "Application added",
  "content": {
    "applicationId": 123
  }
}
```

**Response Fields Description**

| key     | value             | description            |
| ------- | ----------------- | ---------------------- |
| code    | 200001            | result code            |
| message | Application added | result message         |
| content | { applicationId } | created application id |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 400000 | Invalid body          |
| 200001 | user was created      |
