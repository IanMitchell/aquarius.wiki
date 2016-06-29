## Users

The users util can be found in `src/util/users.js`. User and Server parameters correspond with [Discord.js objects](http://discordjs.readthedocs.io/en/latest/).

* `getOwnedServers(user)`: Returns an array of Server objects that the user has created.
* `getUser(id)`: Returns a User object corresponding with the given ID.
* `getNickname(server, user)`: Returns a string. Returns the nickname of the user on the given server. If no nickname exists the method returns their user name.
* `hasRole(server, user, roleName)`: Returns `true` if the User has a role with the given name on the given Server. Returns `false` otherwise.

## Links

The links util can be found in `src/util/links.js`.

* `botLink()`: Returns a string URL for adding the bot to a server.
* `repoLink()`: Returns a string URL to this GitHub repository.

## Strings

The strings util can be found in `src/util/strings.js`.

* `capitalize(string)`: Returns the given string with the first letter capitalized.