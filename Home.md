# Intended features

### :heavy_check_mark: New user message

When a new user joins, send the welcome/introduction message to the `#voorstellen` channel (currently done by Dyno bot).

### :heavy_check_mark: Command: `!accept @{user}`

This command can be used to easily accept a new user onto the server. Upon receiving this command the bot will do the following:

- Check that all of the following are true, otherwise abort:
  - Sender has `Welkomstcomité` role.
  - Command was sent in `#voorstellen` channel.
  - `user` does not have the `Lid` role.
- Delete the command message.
- Give `user` the `Lid` role.
- Send "Welkom @`user`!" to the `#welkom` channel.
- Send `user` the 'access granted' private message (currently usually done by Marein), followed by a message containing the contents of all of the messages that they sent to the `#voorstellen` channel.
- Clean the `#voorstellen` channel:
  - Delete all messages by `user` in the `#voorstellen` channel.
  - Delete all messages prior to the earliest message sent by, or mentioning, a user who does not have the `Lid` role.
- Send message in the `#voorstellen` channel to log the acceptance.

### Help texts

Send help text :heavy_check_mark: on `!help`, on mention and on PM, containing available commands and functionality, and maybe some encouraging fluff text.

### Remind silent user in the `#voorstellen` channel

If a user in the `#voorstellen` channel, who does not have the `Lid` role, is silent for a set amount of time (1 week?), ask this user again to introduce themselves. Possibly do this in batches (check once per day, gather all silent users into one message). Only do this for users who have not said anything at all.

### Remove silent users from the `#voorstellen` channel

If a user in the `#voorstellen` channel, who does not have the `Lid` role, is silent for a set amount of time (2 weeks?), kick this user with an appropriate kick reason message. Post a message to the channel to log this action. Delete the user's messages. Then (after processing all users), clean the `#voorstellen` channel similar to the `!accept` command.

### Post activity schedule before the start of the month

### Post activity reminder on the day of the activity

### Future: post signup reminders for activities that require signup

### Pronoun roles?