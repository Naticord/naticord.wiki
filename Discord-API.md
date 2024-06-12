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

### Getting friends / servers
Now, i'm obviously not gonna paste in my entire friends JSON. I want to keep them private but here's what an example of a friend's JSON data looks like:

```
{
	"id": "channel id",
	"type": friend type,
	"nickname": "friend nickname",
	"user": {
		"id": "user id",
		"username": "chosen username",
		"global_name": "chosen display name",
		"avatar": "avatar data",
		"avatar_decoration_data": avatar decoration data,
		"discriminator": "this doesnt matter",
		"public_flags": idk what this is,
		"clan": same as public_flags
	},
	"since": "when they have joined"
}
```

You can get this information by using the endpoint: `https://discord.com/api/v9/users/@me/relationships`.

You can also get servers by using the endpoint: `https://discord.com/api/v9/users/@me/guilds`.

The server JSON will look like this:

```
{
	"id": "1234132703222431784",
	"name": "Naticord",
	"icon": "202149d2c3f7d25ecad19142996ef89a",
	"owner": true,
	"permissions": "2251799813685247",
	"features": [
		"COMMUNITY",
		"SOUNDBOARD",
		"NEWS"
	]
}
```

This is quite easy to understand. You can parse this to make it look like an actual server.

### Getting messages
You can easily get messages by combining your friends channel ID from earlier and an API endpoint `https://discord.com/api/v9/channels/{channel id}/messages`

Once done you'll get the last 50 messages of a person. You can use `?limit={number}` to limit the number of messages sent back. You also need to reverse the messages as Discord sends the newest message at the top and not the bottom.

### Sending messages
Using the API endpoint from earlier in [Getting Messages](https://github.com/Naticord/naticord/wiki/Discord-API#getting-messages) you can send some JSON data to the API and send a message. Here's a code snippet from Naticord:

```c#
private void SendMessage()
{
    string message = messageBox.Text.Trim();
    if (!string.IsNullOrEmpty(message))
    {
        try
        {
            var postData = new { content = message };
            string jsonPostData = JsonConvert.SerializeObject(postData);

            using (var client = new WebClient())
            {
                byte[] byteArray = Encoding.UTF8.GetBytes(jsonPostData);
                client.Headers[HttpRequestHeader.ContentType] = "application/json";
                client.Headers[HttpRequestHeader.Authorization] = AccessToken;
                byte[] responseArray = client.UploadData($"{DiscordApiBaseUrl}channels/{ChatID}/messages", "POST", byteArray);
                string response = Encoding.UTF8.GetString(responseArray);
            }

            messageBox.Clear();
        }
        catch (WebException ex)
        {
            ShowErrorMessage("Failed to send message", ex);
        }
    }
}
``` 

You can see that it uploads data to the API by using a POST req. You might have to convert this to your language of choice when coding. 

### WIP
Just remember this page isn't complete and will be updated over time.