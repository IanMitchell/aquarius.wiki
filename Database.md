Todo!


## Database Migrations from Previous Versions

### Version 2 -> Version 3 Migration (MongoDB -> PostgreSQL)

> There and back again, a Discord Bot Tale

We haven't officially moved back to PostgreSQL yet, but when we do the final import script will be posted below.

```javascript
// TODO!
```

### Version 1 -> Version 2 Migration (PostgreSQL -> MongoDB)

Due to usage patterns on the official bot not all of the tables were migrated over. The following script converts data from the PostgreSQL table to the Cosmos table:

```javascript
const { Client } = require('pg');
const mongoist = require('mongoist');

const client = new Client({
  host: 'localhost',
  user: '',
  database: 'aquarius',
  password: '',
  port: 5432,
});
client.connect();

const db = mongoist('mongodb://127.0.0.1:27017/aquarius');

async function importSeen(bulk, row) {
  return bulk.insert({
    userId: row.userId,
    lastSeen: row.lastSeen,
  });
}

async function importKarma(bulk, row) {
  return bulk.insert({
    userId: row.userId,
    guildId: row.guildId,
    karma: row.count,
    lastUsage: row.lastGiven,
  });
}

async function importQuote(bulk, row) {
  return bulk.insert({
    guildId: row.guildId,
    channelName: row.channel,
    quoteId: row.quoteId,
    addedBy: row.addedBy,
    quote: row.quote,
    date: row.createdAt,
  });
}

async function importReply(bulk, row) {
  return bulk.insert({
    guildId: row.guildId,
    trigger: row.trigger,
    response: row.response,
  });
}

const imports = [];

[
  ['seens', 'lastSeen', importSeen],
  ['karmas', 'karma', importKarma],
  ['quotes', 'quotes', importQuote],
  ['replies', 'replies', importReply],
].forEach(([table, collection, func]) => {
  imports.push(
    client
      .query(`SELECT * FROM ${table}`)
      .then(res => {
        const bulk = db.collection(collection).initializeOrderedBulkOp();

        res.rows.map(row => func(bulk, row));

        return bulk.execute().then(() => {
          console.log(`Done importing ${table}`);
        });
      })
      .catch(console.error)
  );
});

Promise.all(imports).then(() => {
  console.log('Import Finished');
  client.end();
  db.close();
  process.exit(0);
});

```
