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

### User information
So now that you have the token from either the easy route (token login) or long route (email login) you can now fetch user information. You need to make a request to `https://discord.com/api/v9/users/@me` which brings back a few things. Here's an example:

```
{
	"id": "1125800117245591613",
	"username": "pb4l",
	"avatar": "d77e86a5651efb4abb38762d6d29b2de",
	"discriminator": "0",
	"public_flags": 0,
	"flags": 0,
	"banner": null,
	"accent_color": 0,
	"global_name": "pat",
	"avatar_decoration_data": null,
	"banner_color": "#000000",
	"clan": null,
	"mfa_enabled": true,
	"locale": "en-US",
	"premium_type": 0,
	"email": "redacted for privacy",
	"verified": true,
	"phone": "redacted for privacy",
	"nsfw_allowed": true,
	"linked_users": [],
	"purchased_flags": 10,
	"bio": "hi \nhttps://pronouns.page/@patricktbp\n- i code sometimes\n- android fanboy \n- windows xp - 7 fan\n- taken ❤️",
	"authenticator_types": [
		2
	]
}
```

Here's an example of each:

`id` is the user ID. This may be useful at times but not always.

`username` is the username (hence the name). This is not the display name.

`avatar` is the avatar ID. You can combine this with `https://cdn.discordapp.com/avatars/{user id}/{avatar id}.png` to get the avatar.

`discriminator` use to be the #0001 part of usernames. This is just blank since Discord has switched to a different style.

`public_flags` I really don't know tbh, this isn't used though so it doesn't matter in most cases.

`flags` same as `public_flags`.

`banner` I'm guessing this is referring to the Nitro custom banners. Not really useful.

`accent_color` is most likely the Nitro profile colors.

`global_name` is the display name. This will be most likely what you'll use for your client but keep `username` as a backup.

`avatar_decoration_data` is mostly likely for the new avatar decorations.

`banner_color` is the color of the banner on your profile.

`clan` I really don't know what this is. Probably a clan feature idk.

`mfa_enabled` means 2FA is enabled.

`locale` is what language Discord is in.

`premium_type` this refers to what Nitro you have (Nitro Basic / Nitro)

`email` quite obvious innit?

`verified` means your phone number is verified.

`phone` also quite obvious innit?

`nsfw_allowed` means NSFW content is allowed.

`linked_users` is what things do you have linked to your Discord account (Spotify, Reddit etc.)

`purchased_flags` this is how many times you have bought something from Discord

`bio` also ALSO quite obvious innit?

`authenticator_types` means how many things do you have that you can login with.