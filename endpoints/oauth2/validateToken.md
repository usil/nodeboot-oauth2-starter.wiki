# Validate Access Token

Validates the subject token

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/validate/`

**Method** : `POST`

**Auth required** : No

**Permissions required** : none

## Request

**type: body**

```json
{
  "access_token": "token",
  "appId": 2,
  "permission": "applicationPart"
}
```

**Request Fields Description**

| key          | value           | description                            |
| ------------ | --------------- | -------------------------------------- |
| access_token | token           | The subject access token               |
| appId        | 2               | The app where the permission belows to |
| permission   | applicationPart | The application part                   |

## Response

```json
{
  "code": 200001,
  "message": "Token is valid",
  "content": {
    "subject": {
      "id": 1,
      "name": "Subject Name",
      "subjectType": "user"
    }
  }
}
```

**Response Fields Description**

| key         | value          | description                                     |
| ----------- | -------------- | ----------------------------------------------- |
| code        | 200001         | result code                                     |
| message     | Token is valid | result message                                  |
| content     | Object         | The response of the subject token introspection |
| id          | 1              | The subject identifier                          |
| name        | Subject Name   | The subject name                                |
| subjectType | user           | The type of subject client or user              |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 400000 | Invalid body          |
| 400003 | Invalid token         |
| 200001 | option was created    |
