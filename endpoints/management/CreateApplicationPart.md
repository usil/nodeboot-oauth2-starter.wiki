# Create Application

Creates an application

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/part/`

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
  "partIdentifier": "partIdentifier",
  "applications_id": 1
}
```

**Request Fields Description**

| key             | value          | description                     |
| --------------- | -------------- | ------------------------------- |
| partIdentifier  | partIdentifier | The application part identifier |
| applications_id | 1              | The parent application id       |

## Response

```json
{
  "code": 200001,
  "message": "Application part added",
  "content": {
    "applicationPartId": 123
  }
}
```

**Response Fields Description**

| key     | value                  | description                 |
| ------- | ---------------------- | --------------------------- |
| code    | 200001                 | result code                 |
| message | Application part added | result message              |
| content | { applicationPartId }  | created application part id |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description                  |
| ------ | ---------------------------- |
| 500000 | Not categorized error        |
| 400000 | Invalid body                 |
| 200001 | application part was created |
