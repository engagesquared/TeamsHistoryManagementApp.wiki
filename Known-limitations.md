## App installation is desirable

The app can only send messages to users and teams who have the bot added. To mitigate this limitation and reach a wider audience, add the bot to a chat as well as in the teams to allow calling the bot.

It is not necessary to add a bot to a team to call the bot from message extension. The only issue in this case - the bot doesn't have access to the team/channel context, so in the report the channel/team name will be replaced on the internal channel id.

## Message throttling

Unless your bot is whitelisted for higher limits, the bot's attempt at sending a message will get throttled at 8,000 messages every 30 minutes (rolling window). If you exceed this limit, you will see messages in the throttled state. 

## No retries

If your message is throttled, there is no retry. There is also no way for the creator to explicitly retry sending a failed message.
