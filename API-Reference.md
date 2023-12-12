# Endpoints

## Auth
/api/v1/auth

### `POST` /token
The endpoint creates a JWT token for the user to authenticate with the server.

#### <u>Body Params</u>

**username** [required]

type: String

User's name that should be used for authentication. Used by JWT to create the authentication token.

#### <u>Response</u>
200 - Received when the request was successful.

Response example:
```
{
    token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImdvcGFyaXR5IiwiaWF0IjoxNzAxOTY4OTc5LCJleHAiOjE3MDE5NzA3Nzl9.DvOpNE7o9rq6p0CSD3pMnE1eX1E3yn4ZS0pIhD38ia4
}
```

422 - Received when username is missing from the request. This error is accompanied by the following message: "Missing username in request body".

## Logs
/api/v1/logs

### `GET` /
The endpoint will get all the logs in the DB, paginated and filtered according to the query params sent.

#### <u>Query Params</u>
**page** [optional]

type: int

Number of the page that should be retrieved by the endpoint. Defaults to the first page.

**logsPerPage** [optional]

type: integer

Number of logs that should be retrieved per page. This will affect the selection of the first log of the page being requested because when searching for the logs to be sent, the server will assume all previous pages had <logsPerPage> logs per page. Defaults to the server's env variable DEFAULT_LOGS_PER_PAGE.

**filters** [optional]

type: object

In this object should be sent any filters that the user may wish to apply to the search. The server is prepared to filter the log search by level, component, and the log message itself. The level and component fields both expect an array of strings containing the value the user wishes to see reflected in the result and the message field should contain the message or part of it.

Params example:
```
{
    level: ['level x', 'level y'],
    component: ['component x', 'component y'],
    message: 'log message search',
}
```

#### <u>Response</u>
200 - The response will always be 200 and will contain an array of the logs matching the search. If no logs match the search params the array will be empty.

Response example:
```
[
    {
        ... log object from DB
    },
    ...
]
```

The response to this request will also contain 2 headers to assist navigation:

**Has-Next-Page**

This header will take the value of 0 if the user requested the last page of logs matching the search params and will take the value of 1 otherwise.

**Total-Log-Count**

This header will contain the log collection size.

### `POST` /
#### <u>Body Params</u>
#### <u>Response</u>
### `GET` /:id
#### <u>Body Params</u>
#### <u>Response</u>
### `GET` /next/:id
#### <u>Body Params</u>
#### <u>Response</u>
### `GET` /previous/:id
#### <u>Body Params</u>
#### <u>Response</u>
### `POST` /options
#### <u>Body Params</u>
#### <u>Response</u>