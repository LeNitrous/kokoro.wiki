The configuration file is not currently included in the repository but can be generated when first running a bot's instance. It is a JSON Object where you can define a bot's behavior and required input. Listed below are the required:

```json
{
 "token": "",
 "owner": "",
 "prefix": "]",
 "reply": {
   "SITUATION": "Message"
 }
};
```

* `token` - A string that requires your bot's [token](https://discordapp.com/developers/applications/me).
* `owner` - A string number that requires your client id.
* `prefix` - A string used to know a command is issued.
* `reply` - A string used to send a message when a situation occurs.
  * `SITUATION` - A situation
  * `Message` - The message that the bot sends to a channel.