## Philosophy
We create [mongoose](http://mongoosejs.com/) models and typescript interfaces for every data structure in the database.

We use BigInt's for ids instead of strings because of a better performance. _Note that they will get encoded if you send them_

## Documentation
Have a look at the mongoose documentation to get familiar with it: https://mongoosejs.com/docs/

or watch this tutorial: https://youtu.be/WDrU305J1yw

## Getting Started
```ts
import mongoose from "mongoose";
```
and now you can query the database, here are some examples:
```ts
import { GuildModel} from "fosscord-server-util";

await new GuildModel({ ... }).save();

const guild = await GuildModel.findOne({id: ...}).exec();
```

## Models
We have mongoose Database Models and additionally [TypeScript Interfaces](https://www.typescriptlang.org/docs/handbook/interfaces.html).

They are located in the repo ``fosscord-server-util`` under ``/src/models/``.

To add your own Database Model, create a new file and export the model and the interface.

Example:
```ts
export interface Event extends Document {
	guild_id?: bigint;
	user_id?: bigint;
	channel_id?: bigint;
	created_at?: number;
	event: EVENT;
	data?: any;
}

export const EventSchema = new Schema({
	guild_id: Types.Long,
	user_id: Types.Long,
	channel_id: Types.Long,
	created_at: { type: Number, required: true },
	event: { type: String, required: true },
	data: Object,
});

export const EventModel = model<Event>("Event", EventSchema, "events");
```