## The Discord API
The Discord API is, well confusing. But it's mostly just JSON and once you get it right it will work like a charm. So let's get into it.

### Logging in
You can implement logging in in many ways. You can use token login by making a request to the API with the Authorization header with the token in that and your good to go. But that's not very practical is it? You might want to use `https://discord.com/api/v9/auth/login` to use email login. 

A JSON request to that endpoint looks something like:

```
{
    "login": "email",
    "password": "pass",
    "undelete": false,
    "login_source": null,
    "gift_code_sku_id": null
}
```

But the only one we care about is the login and password headers. You can leave the rest if it is a bool then false or null if a value. The API will then send back if correctly inputted:
```
{
  "user_id": "user id",
  "mfa": true,
  "sms": false,
  "ticket": "keep track of this",
  "backup": true,
  "totp": true,
  "webauthn": null
}
```

The one's we really need to keep track of are `mfa` and `ticket`.

If we want to implement 2FA we are going to need to keep track of those 2 above. To ask for 2FA we are going to have to use the endpoint: `https://discord.com/api/v9/auth/mfa/totp`. Remember those 2 from earlier? Well, the MFA one says basically if the account needs 2FA or not. Otherwise it would have just sent back the token and you can take that and login, but we need 2FA here. A JSON request to the endpoint looks like:

```
{
  "code": "mfa code",
  "ticket": "ticket from the login auth",
  "login_source": null,
  "gift_code_sku_id": null
}
```

The code is the code from the 2FA app (Google Authenticator or Authy) and the ticket is what we have recieved earlier from the email endpoint. Once have both set up correctly you can then send it to the API and the response will be the token.