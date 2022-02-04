# Generate Access Token

Generates the token

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/token/`

**Method** : `POST`

**Auth required** : No

**Permissions required** : none

## Request

**type: query**

```json
{
  "grant_type": "client_credentials",
  "client_id": 1,
  "client_secret": "secret"
}
```

**type: body**

```json
{
  "username": "someUsername",
  "password": "userPassword"
}
```

**Request Fields Description**

| key           | value              | description                                               |
| ------------- | ------------------ | --------------------------------------------------------- |
| grant_type    | client_credentials | Send client_credentials for a client password for an user |
| client_id     | 1                  | The client id                                             |
| client_secret | secret             | The client secret                                         |
| username      | someUsername       | The user username                                         |
| password      | userPassword       | The user password                                         |

## Response

```json
{
  "code": 200001,
  "message": "Token generated for client 1",
  "content": {
    "jwt_token": "token",
    "name": "Subject name",
    "description": "Subject description",
    "client_id": 1,
    "identifier": "clientIdentifier",
    "roles": [1, 2]
  }
}
```

**Response Fields Description**

| key         | value                        | description                                                   |
| ----------- | ---------------------------- | ------------------------------------------------------------- |
| code        | 200001                       | result code                                                   |
| message     | Token generated for client 1 | result message                                                |
| content     | Object                       | The response of the client or user generated token            |
| jwt_token   | token                        | The generated token                                           |
| name        | Subject Name                 | The subject name                                              |
| description | Subject description          | The subject description                                       |
| client_id   | 1                            | The client id only showed if grant_type is client_credentials |
| user_id     | 1                            | The user id if grant_type is password                         |
| identifier  | clientIdentifier             | The client identifier if grant_type is client_credentials     |
| username    | userUsername                 | The user username if grant_type is password                   |
| roles       | [1, 2]                       | The clients or user roles id array                            |

**Response codes**

- If response is success, http **status** will be **201** and **code** in body will be **200001**

| code   | description                              |
| ------ | ---------------------------------------- |
| 500000 | Not categorized error                    |
| 400001 | Incorrect client secret or user password |
| 400011 | Client can not generate short live token |
| 400004 | Client or user not found                 |
| 200001 | option was created                       |
