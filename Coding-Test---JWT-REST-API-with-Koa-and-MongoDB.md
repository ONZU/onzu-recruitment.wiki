# JWT REST API with Koa and MongoDB
Implement a REST API Microservice to issue JSON Web Tokens using the node.js framework Koa (http://koajs.com) and MongoDB.

## Requirements

### User Schema

A user in the MongoDB collection must have the following schema:
```json
{
  "_id": ObjectId,
  "username": String,
  "password": String,
  "name": String,
  "email": String,
  "apps": String[]
  "roles": String[]
}
```

Example:
```JSON
{
  "_id": ObjectId("530c17c1fb8c96752498e120"),
  "username": "foo",
  "password": "$2a$05$ANZrgWJqVo9j1tqgCMwe2.LCFnU43bUAYW9rA3Nsx4WchPM.cELEi",
  "name": "Foo Bar",
  "email": "foobar@onzu.com",
  "apps": ["myapp"],
  "roles": ["admin"]
}
```

Passwords must be hashed with Bcrypt.

### Issue a new token

To issue a new token, implement the route `POST /token` that will accept the following JSON payload:

```json
{
  "username": "foo",
  "password": "bar",
  "app": "myapp"
}
```

Validate the credentials by looking up the user in a MongoDB collection and verify username, password and if user has access to the requested app.

If the specified credentials could not be verified, return `HTTP 401 Unauthorized`.

If the credentials are valid generate a new JWT using `HS256` with the following claims/payload:
```json
{
  "iss": "onzu.com",
  "sub": dbUser.username,
  "aud": request.body.app,
  "exp": Date.now() + (7 * 24 * 60 * 60 * 1000),
  "iat": Date.now(),
  "ctx": {
    "app": request.body.app,
    "user": {
      "username": dbUser.username,
      "id": dbUser._id.toString(),
      "display": dbUser.name,
      "email": dbUser.email
    },
    "roles": dbUser.roles
  }
}
```

`dbUser` refers to the verified user object from the database. `request.body` refers to the JSON payload sent to the `POST /token` endpoint.

### Retrieve token

To retrieve a token's payload implement the route `GET /token`. The endpoint will return the payload of the token specified in the `Authorization` HTTP header. This endpoint must return 401 Unauthorized if no `Authorization` header has been set, the header value has an invalid format (expecting `Bearer <token>`) or the specified token is invalid.

### Revoke token (optional)

To revoke a token implement the route `DELETE /token`. The endpoint will add the token specified in the `Authorization` HTTP header to a revocation list.

The revocation list is stored in Redis. Use a proper key to identify a token. An entry is automatically removed when the token expires (use Redis TTL feature).

The endpoint must return 401 Unauthorized if no `Authorization` header has been set, the header value has an invalid format (expecting `Bearer <token>`) or the specified token is invalid.

Update route `GET /token` to verify the specified token has not been revoked. If the token has been revoked, return 401 Unauthorized.