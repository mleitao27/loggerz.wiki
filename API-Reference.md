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
    token:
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
#### <u>Response</u>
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