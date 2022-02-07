# Get Applications

Select a list of applications

**Base Url** : `http://your-app-base-url.com`

**Endpoint** : `/auth/application/`

**Method** : `GET`

**Auth required** : Yes

| header key    | header value    | description                           |
| ------------- | --------------- | ------------------------------------- |
| Authorization | BEARER jwtToken | access_token generated using `/token` |

**Permissions required** : Access string 'OAUTH2_application:select'

## Response

```json
{
  "code": 200000,
  "message": "Select completed",
  "content": [
    {
      "id": 1,
      "identifier": "Application"
    }
  ]
}
```

**Response Fields Description**

| key        | value            | description                       |
| ---------- | ---------------- | --------------------------------- |
| code       | 200000           | result code                       |
| message    | Select completed | result message                    |
| content    | Array            | An array of the applications      |
| id         | 1                | the id of the application         |
| identifier | Application      | The identifier of the application |

**Response codes**

- If response is success, http **status** will be **200** and **code** in body will be **200000**

| code   | description               |
| ------ | ------------------------- |
| 500000 | Not categorized error     |
| 200000 | application list selected |
