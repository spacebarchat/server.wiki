## Philosophy
We wanted a Database abstraction layer for different DB Engines and to easily access the database much like like accessing an object.

The [lambert-db](https://www.npmjs.com/package/lambert-db) library design facilitates to exchange the underlying database engine without changing the code.

Also it only get/set the necessary data for the operations and not the whole table unlike quick.db.

We use BigInt's for ids instead of strings because of a better performance. _Note that they will get encoded if you send them_

## Documentation
Have a look at the database documentation to get familiar with the lambert-db API. _I promise its easy ;)_

https://www.npmjs.com/package/lambert-db

## Getting Started
Import the Database file located in the package ``fosscord-server-util`` under the hood we use MongoDB, but you don't need to know anything about it.
```ts
import { db } from "fosscord-server-util";
```
and now you can query the database, here are some examples:
```ts
const user: User = await db.data.user({ email }).get()
await db.data.users.push(user);
```

## Models
We don't have any mongoose Database Models, but we have [TypeScript Interfaces](https://www.typescriptlang.org/docs/handbook/interfaces.html).

They are located in ``/src/models/``.

If you query or update the Database you must comply with the TypeScript interface.
So annotate your variables with the corresponding interfaces types.

To add your own Database Model, create a new file and export the interface.

Example:
```ts
export interface Role {
	color: number;
	hoist: boolean;
	managed: boolean;
	mentionable: boolean;
	name: string;
	permissions: bigint;
	position: number;
}
```