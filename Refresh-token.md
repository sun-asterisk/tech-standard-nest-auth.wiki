The refresh token route is used to refresh the access token. It accepts a JSON object with the following properties:
- `refresh_token` - The refresh token.

For example:
```json
{
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOnsiaWQiOjE3fSwiaWF0IjoxNjc1NzUzMDcxLCJleHAiOjE2NzYzNTc4NzF9.afFx3qU3pmPYYcym20ALARPOvyIwbXIBD5QIl4pky94"
}
```

The refresh token route will automatically verify the refresh token and return a new access token. If the refresh token is valid, it will return a JSON object with the following properties:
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

You can use the option `enableRefreshTokenRotation` to enable refresh token rotation, if it is enabled, the refresh token will be rotated after each refresh token request.

If the refresh token is invalid, it will return an error with status code `401`.
If you need to customize the refresh token response, you can providing a custom method `onBeforeRefreshTokenResponse` in the `UserService` class, this method will be called before the response is sent to the client and it will receive `user`, `refreshToken`, `accessToken`, `refreshTokenExpiresAt`, `accessTokenExpiresAt`  as parameters. Read more about `UserService` in the `Customization` section.