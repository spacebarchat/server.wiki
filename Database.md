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
const user: User = await db.data.user({ email }).get()
await db.data.users.push(user);
```

## Models
We don't have any mongoose Database Models, but we have [TypeScript Interfaces](https://www.typescriptlang.org/docs/handbook/interfaces.html).

They are located in ``/src/models/``.

If you query or update the Database you must comply with the TypeScript interface schemas.
So annotate your variables with the corresponding interfaces:
```ts
import { Role } from "/src/models/Role"

const role: Role = {
	color: 0;
	hoist: true;
	managed: false;
	mentionable: true;
	name: "Admin";
	permissions: 8;
	position: 1;
}
```

To add your own Database Model, create a new file and export the interface