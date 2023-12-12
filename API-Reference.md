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
**Error**

422 - Received when username is missing from the request. This error is accompanied by the following message: "Missing username in request body".

**Success**

200 - Received when the request was successful.

Response example:
```
{
    token:
}
```

## Logs
/api/v1/logs