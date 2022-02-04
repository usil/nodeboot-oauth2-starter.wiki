# Create User

Creates an user

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/user/`

**Method** : `POST`

**Auth required** : Yes

| header key    | header value    | description                           |
| ------------- | --------------- | ------------------------------------- |
| Authorization | BEARER jwtToken | access_token generated using `/token` |

**Permissions required** : Access string 'OAUTH2_user:create'

## Request

**type: body**

```json
{
  "username": "superuser",
  "password": "123456",
  "description": "This is a super user",
  "name": "Jane",
  "roles": ["admin"]
}
```

**Request Fields Description**

| key         | value                | description           |
| ----------- | -------------------- | --------------------- |
| username    | superuser            | username              |
| password    | 123456               | user password         |
| description | This is a super user | user description      |
| name        | Jane                 | user name             |
| roles       | ["admin"]            | The roles of the user |

## Response

```json
{
  "code": 200001,
  "message": "User added",
  "content": {
    "userId": 123
  }
}
```

**Response Fields Description**

| key     | value      | description     |
| ------- | ---------- | --------------- |
| code    | 200001     | result code     |
| message | User added | result message  |
| content | { userId } | created user id |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 400000 | Invalid body          |
| 200001 | user was created      |
