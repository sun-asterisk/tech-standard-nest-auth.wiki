The register route is used to create a new user. It accepts a JSON object with the following properties:
- `email` - The user's email address.
- `username` - The user's username.
- `password` - The user's password.

For example:

```json
{
    "username": "testuser11",
    "email": "testuser11@alp.local",
    "password": "testuser11"
}
```

The register route will automatically hash the password using `argon2` and save the user to the database. It will return a JSON object that corresponds to the `User` entity (without password field), for example:
```json
{
  "id": 1,
  "username": "user1234",
  "email": "testuser01@local.ltd"
}
```

By default, the register service will accept any fields in the request body, and will save them to the database corresponding to the `User` entity.
You can customize this behavior by providing a custom `UserService` class with custom `register` method.

If you need to send a confirmation email to the user, you can providing a custom method `onBeforeRegisterResponse` in the `UserService` class, this method will be called before the response is sent to the client and it will receive `request body`, `confirmation token`, `user object` as parameters.

Read more about `UserService` in the `Customization` section.