# Endpoints

## Auth
/api/v1/auth

### `POST` /token
The endpoint creates a JWT token for the user

#### <u>Body Params</u>

**username** [required]

type: String

User's name that should be used for authentication. Used by JWT to create the authentication token.

#### <u>Responses</u>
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