# There are three routes for forgot password:
- Request reset password
- Confirm reset password
- Reset password

## Request reset password
The Request reset password route is used to send a reset password email to the user. It accepts a JSON object with the following properties:
- `email` - The user's email address.

For example:
```json
{
    "email": "testuser11@alp.local"
}
```

With this route, you have to provide a custom method `onBeforeForgotPasswordResponse` in the `UserService` class, this method will be used to send the reset password email to the user. This method will be called before the response is sent to the client and it will receive the user object and the reset password token as parameters. Read more about `UserService` in the `Customization` section.

## The confirm reset password route
The confirm reset password route is used to confirm the reset password request. It is a GET route with the following query parameters:
- `token` - The reset password token.

If the token is valid, it will return a JSON object with the following properties:
- ok - The status of the request.

For example:
```json
{
  "ok": true
}
```

## The reset password route
The reset password route is used to reset the user's password. It accepts a JSON object with the following properties:
- `token` - The reset password token.
- `password` - The new password.
- `old_password` - The old password.

For example: 
```json
{
  "token": "the forgot password token",
  "old_password": "passwordRequired@123",
  "password": "passwordRequired@123"
}
```

The `token` and `old_password` are not required together, you can use one of them. These are two ways to reset the password
- The first one is to use the reset password token: The reset password request case
- The second one is to use the old password: The user is logged in and wants to change his password.