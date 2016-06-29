If you have a variable that you want configurable across servers the Settings store is what you want to use. All commands have an instance of the Settings store through the `Command` subclass.

At its core you'll really be interacting with two different methods. In your command constructor you'll want to register the option. For instance, let's say you want to let Servers name Karma. You'd want to use the `addKey(configName, defaultValue, description)` method:

```javascript
constructor() {
  super();
  this.settings.addKey('name', 'Karma', 'What to call Karma on your server');
}
```

This creates a configurable `name` setting with a default value of `Karma`. The description is given to server admins when they add the command to their Server.

Then in your `message(msg)` method you'd want retrieve that value by calling `this.getSetting(server, name)`:

```javascript
const name = this.getSetting(server, 'name');
```

## Data Validation

Please note that the Settings store doesn't currently enforce any data validation. If you create a setting that expects an integer it's best to create a dedicated retrieval method. For instance, if we want to have a Karma Cooldown setting the get method might look like this:

```javascript
  getCooldown(server) {
    const defaultCooldown = 60;
    let val = parseInt(this.getSetting(server, 'cooldown'), 10);

    if (isNaN(val)) {
      val = defaultCooldown;
    }

    val = Math.max(10, val);

    return val;
  }
```

### A note on the API

You may have noticed the `this.settings.addKey` vs `this.getSetting` naming difference - right now settings are automatically namespaced and this naming convention helps enforce that. I'm hoping to standardize the methods soon in a future update. Sorry!