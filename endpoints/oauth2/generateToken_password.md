# Password Grant

The Password grant is used when the application exchanges the user’s username and password for an access token. This is exactly the thing OAuth was created to prevent in the first place, so you should never allow third-party apps to use this grant.

**Base Url** : `{{eventhos-api-base-url}}`

**Endpoint** : `/auth/token`

**Method** : `POST`

**Auth required** : No

**Permissions required** : none

## Request

**type: body**

```
username=*********&password=*******&grant_type=password
```

**Request Headers Description**

| key         | value                        | description                                                   |
| ----------- | ---------------------------- | ------------------------------------------------------------- |
| content-type | application/x-www-form-urlencoded | Sends encoded data to the server using the request body  in the form of key=value pairs |

**Request Fields Description**

| key           | value              | description                                               |
| ------------- | ------------------ | --------------------------------------------------------- |
| grant_type    | password |  The grant_type parameter must be set to **password**. |
| username     | jane | The user's username.| 
| passwprd | *******  | The user's password. |

This request is similar to the oauth2 spec:

- https://www.oauth.com/oauth2-servers/access-tokens/password-grant/

## Response


```json
{
  "code": 200000,
  "message": "Token generated for client *****",
  "content": {
    "jwt_token": "******",
    "name": "Subject name",
    "description": "Subject description",
    "roles": [1, 2]
  }
}
```

**Response Fields Description**

| key         | value                        | description                                                   |
| ----------- | ---------------------------- | ------------------------------------------------------------- |
| code        | 200000                       | success. http **status** will be **201**|
| message     | Token generated for client 1 | result message                                                |
| content     | Object                       | The response of the client or user generated token            |
| jwt_token   | token                        | The generated token                                           |
| name        | Subject Name                 | The subject name                                              |
| description | Subject description          | The subject description                                       |
| user_id     | 1                            | The user id if grant_type is password                         |
| username    | userUsername                 | The user username if grant_type is password                   |
| roles       | [1, 2]                       | The clients or user roles id array                            |

**Response codes**


| code   | description                              |
| ------ | ---------------------------------------- |
| 400001 | Incorrect client secret or user password |
| 400011 | Client can not generate short live token |
| 400004 | Client or user not found                 |
| 500000 | Not categorized error                    |