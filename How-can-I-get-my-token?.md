Your token is basically your authentication to Discord, say you want to send a message, Discord uses that token to verify it's you. You can use that token for logging in, basically anything Discord API related. Sadly only just recently Discord has blocked off access to the e-mail login for 3rd party clients, leaving this the only option for logging in. (Hopefully a workaround will come soon!)

# How to get your token
1. Log in to Discord on the website
2. Open DevTools (Hotkey should be F12)
3. Go to the Network pane
4. Filter by XHR requests
5. Check something like a `science` request
6. Click on the request then in the Headers tab try to find Authorization, then copy the value of it.
7. You now have your token!
---
This has only been tested on Firefox and may be different on Chrome, please let me know in "Issues" if that is the case.