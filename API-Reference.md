# Endpoints

## Auth
/api/v1/auth

### `POST` /token
The endpoint creates a JWT token for the user to authenticate with the server.

#### <u>Body Params</u>

**username** [required]

type: string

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

type: integer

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
The endpoint adds a new log to the collection.

#### <u>Body Params</u>
The entire body of the request will be added as the new entry in the DB.

#### <u>Response</u>
200 - The response contains the newly added log.

Response example:
```
{
    ... log object from DB
}
```

### `GET` /:id
This endpoint retrieves from the DB a single log matching the id passed in the URL.

#### <u>Request Params</u>
**id** [required]

type: string

The MongoDB _id should be passed as part of the request's URL.

#### <u>Response</u>
200 - The log matching the id will be sent in the response.

Response example:
```
{
    ... log object from DB
}
```

404 - An empty response will be sent if no log in the collection matches the id.

### `GET` /next/:id
This endpoint retrieves from the DB log that was added after the one that matches the id passed in the URL.

#### <u>Request Params</u>
**id** [required]

type: string

The reference MongoDB _id should be passed as part of the request's URL so the next log can be retrieved.

#### <u>Response</u>
200 - The log after the one matching the id will be sent in the response.

Response example:
```
{
    ... log object from DB
}
```

404 - An empty response will be sent if there are no more logs after the one matching the id.

### `GET` /previous/:id
This endpoint retrieves from the DB log that was added before the one that matches the id passed in the URL.

#### <u>Request Params</u>
**id** [required]

type: string

The reference MongoDB _id should be passed as part of the request's URL so the previous log can be retrieved.

#### <u>Response</u>
200 - The log before the one matching the id will be sent in the response.

Response example:
```
{
    ... log object from DB
}
```

404 - An empty response will be sent if there are no more logs before the one matching the id.

### `POST` /options
The endpoint will return all the available options for a specific field of the documents found in the DB.

#### <u>Body Params</u>
**type** [required]

type: string

The type of options the user wants to retrieve should be specified in the requests body. This type should match a field in any document found in the DB.

#### <u>Response</u>
200 -  An array will be sent containing all the options found in the collection for the field type specified in the request.
Response example:
```
[
    option x,
    option y,
    option z
]
```

404 - An empty response will be sent if no fields are found in any of the collection's entries that match the type.