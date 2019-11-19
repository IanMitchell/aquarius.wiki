You'll first need to [create a bot](https://discordapp.com/developers/applications/) and add the bot to a development server.


## Node.js

Install version 12 or later of [Node.js](https://nodejs.org/en/download/).

## Firestore

Sign up for a Firebase account and create a Cloud Firestore database. To connect to it, create a file named `.keyfile.json` with your Firebase credentials. You can [follow the instructions here](https://cloud.google.com/firestore/docs/quickstart-servers#set_up_authentication) to get the contents of the file.


## Environmental Variables

Create a `.env` file with the following API keys:

```
NODE_ENV=development
TOKEN=?
CLIENT_ID=?
SENTRY=?
DICTIONARY_API_KEY=?
HEARTHSTONE_KEY=?
TIMBER_KEY=?
SHOWTIMES_SERVER=?
SHOWTIMES_KEY=?
TVDB_API_KEY=?
GITHUB_API_TOKEN=?
DARK_SKY_API_KEY=?
MAPBOX_API_KEY=?
FIREBASE_KEYFILE=.keyfile.json
FIREBASE_PROJECT=?
DIGITAL_OCEAN_API=?
ALPHA_VANTAGE_KEY=?
```

<details>
  <summary>
    <strong>How to get API Keys</strong>
  </summary>

TODO: Describe how to get each API Key

</details>

## Install Dependencies

Run the following to install all of the dependencies:

    $ yarn install

If you get a `node-gyp` error you might need to install Python 2.7.

## Running the bot

Each time you make a change you'll need to restart the bot. You can run it with the following command:

    $ yarn start

The bot will take a few seconds to connect. You can test it by sending `ping` in a channel it can respond in (Aquarius should reply with `pong`).
