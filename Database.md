## Philosophy
We wanted a Database abstraction layer for different DB Engines and to easily access the database much like like accessing an object.

The [lambert-db](https://www.npmjs.com/package/lambert-db) library design facilitates to exchange the underlying database engine without changing the code.

Also it only get/set the necessary data for the operations and not the whole table unlike quick.db.

## Documentation
Have a look at the database documentation to get familiar with the lambert-db API. _I promise its easy ;)_

https://www.npmjs.com/package/lambert-db

## Getting Started
Import the Database file located in ``/src/util/Database.ts`` under the hood we use MongoDB, but you don't need to know anything about it.
```ts
import db from "../util/Database";
```
and now you can query the database, some examples:
```ts
const user = await db.data.user({ email }).get()
await db.data.users.push(user);
```