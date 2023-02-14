The login route is used to authenticate a user. It accepts a JSON object with the following properties:
- `email` - The user's email address.
- `password` - The user's password.

For example:

```json
{
    "username": "testuser11",
    "password": "1234567"
}
```

The login route will automatically hash the password using `argon2` and compare it to the password in the database. If the password is correct, it will return a JSON object with the following properties:
- `access_token` - The access token.
- `refresh_token` - The refresh token.
- `token_type` - The token type.
- `expires_at` - The access token expiration time.

For example:
```json
{
  "refresh_token": "refresh_token_secret",
  "access_token": "access_token_secret",
  "token_type": "bearer",
  "expires_at": 1672670323
}
```

If the password is incorrect, it will return an error with status code `401`.

If you need to customize the login response, you can providing a custom method `onBeforeLoginResponse` in the `UserService` class, this method will be called before the response is sent to the client and it will receive `user`, `refreshToken`, `accessToken`, `refreshTokenExpiresAt`, `accessTokenExpiresAt`  as parameters. Read more about `UserService` in the `Customization` section.