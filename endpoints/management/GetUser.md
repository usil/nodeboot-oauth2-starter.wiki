# Get One User

Selects one user

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/user/:id/`

**Method** : `GET`

**Auth required** : Yes

| header key    | header value    | description                           |
| ------------- | --------------- | ------------------------------------- |
| Authorization | BEARER jwtToken | access_token generated using `/token` |

**Permissions required** : Access string 'OAUTH2_user:select'

## Request

**type: params**

```json
{
  "id": 1
}
```

**Request Fields Description**

| key | value | description |
| --- | ----- | ----------- |
| id  | 1     | The user id |

## Response

```json
{
  "code": 200000,
  "message": "Select completed",
  "content": [
    {
      "id": 1,
      "subjectId": 1,
      "description": "User description",
      "name": "User name",
      "username": "someUsername",
      "roles": [
        {
          "id": 1,
          "identifier": "roleIdentifier",
          "parts": [
            {
              "id": 1,
              "applicationPartName": "applicationPartIdentifier",
              "allowed": ["*", "select", "create", "update", "delete"]
            }
          ]
        }
      ]
    }
  ]
}
```

**Response Fields Description**

| key     | value            | description                     |
| ------- | ---------------- | ------------------------------- |
| code    | 200000           | result code                     |
| message | Select completed | result message                  |
| content | Array of user    | Array of length 1 with the user |

**Response codes**

- If response is success, http **status** will be **200** and **code** in body will be **200000**

| code   | description           |
| ------ | --------------------- |
| 500000 | Not categorized error |
| 400004 | user not found        |
| 200000 | user selected         |
