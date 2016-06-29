The trigger utilities live in `src/util/triggers.js` and contain the following methods. Each method parameter takes in [Discord.js](http://discordjs.readthedocs.io/en/latest/) objects unless otherwise specified (ie, a `message` parameter should be a Discord.js Message object):

## The Method You Should Use

`messageTriggered(message, trigger)`

When you're writing a command that triggers off of certain phrases the `messageTriggered` function will automatically handle different scenarios for you. Aquarius has a policy of accepting `@aquarius msg`, `.msg`, and `!msg` formatting. The `messageTriggered` method accounts for these different styles for you. When you're using it you just write the trigger for `msg` and ignore the rest.

`messageTriggered` runs the following checks:
* If the message is sent from a bot, return false. General Discord bot policy is to not respond to other bots.
* If the message is coming from a Query, return false. 
* If the message is from an `@Aquarius` tag run the trigger and return the regex match.
* If the message is from an `@AquariusNick` tag run the trigger and return the regex match.
* If the message is from a `.` or `!` tag run the trigger and return the regex match.
* Return false

For example, if you want to test for a "8ball" trigger you'd use the message like this:

```javascript
if (triggers.messageTriggered(msg, /^8ball .+$/i)) {
   ....
}
```

This will match `@aquarius 8ball will you work?`, `.8ball will you work?`, `!8ball will you work?`, and `@AquariusNick 8ball will you work?` messages for you.

## Constants

* `mentionRegex`: A regex string that matches Discord mentions. The Discord mention format changes depending on several factors; this regex will catch them all. If you need to check for a mention in a Message object it is highly recommended to use this variable. For instance, ``new RegExp(str, `tell ${mentionRegex} hi`)``. 

## All Methods

**Note:** Again, Commands will *almost always* want to use `messageTriggered`. The rest are for specific circumstances and aren't as encompassing.

* `botMention()`: Returns a formatted mention for the bot. Generally not needed by Commands.
* `mentionTrigger(message)`: Returns `true` if the message starts with a bot name mention and `false` otherwise.
* `nicknameMentionTrigger(message)`: Returns `true` if the message starts with a bot nickname mention and `false` otherwise.
* `dotTrigger(message)`: Returns `true` if the message starts with a `.` and false otherwise.
* `exclamationTrigger(message)`: Returns `true` if the message starts with a `!` and false otherwise.
* `customTrigger(message, trigger)`: Trigger is a regex object or string. Returns `true` if the sender is not a bot and the trigger matches the message. Returns `false` otherwise.
* `messageTriggered(message, trigger)`: Trigger is a regex object or string. Returns a regex match if a message sender is not a bot and the trigger matches on the message. Returns `false` otherwise.