A new command should go in `src/commands` and have the following format:

```javascript
const Command = require('../core/command');

class CommandName extends Command {
  constructor() {
    super();
    this.description = 'A new command!';
  }

  helpMessage(server) {
    return super.helpMessage();
  }

  message(msg) {
    return false;
  }
}

module.exports = new CommandName();
```

Commands have several different class variables assigned to them - `name`, `log`, `client`, and `settings`.

* **Name** - The name of your command. This is automatically set as the class name - if you need to overwrite it, set it in the constructor. 
* **Log** - An instance of the `debug` npm package. You can log to the console by using `this.log('my message here');` anywhere in your command.
* **Client** - The Aquarius Client object. You can find more about the Client API on the official [Discord.js documentation](http://discordjs.readthedocs.io/en/latest/docs_client.html).
* **Settings** - A reference to the settings framework (see the Settings page).

The `helpMessage` function is called whenever someone types `.help [your command name]`. The super method returns some default information which you can then expand on (for instance, you can add a usage or example section). If you don't need to add anything you can remove the method from your command file. A [Discord.js Server object](http://discordjs.readthedocs.io/en/latest/docs_server.html) is passed in to signify what server the help request originated from.

The `message` function is called every time a message is sent in a Discord channel the bot is in. The message object comes from Discord.js - you can [read about it here](http://discordjs.readthedocs.io/en/latest/docs_message.html). Aquarius provides a framework to allow you to easily parse and interact with the message and Discord API - other pages cover the main areas.

Your command class will be as standard JavaScript class file - You can add additional methods as necessary!