## Philosophy
Every discord server instance should be completely configurable in every way, without the need to change the source code.

The config should have reasonable defaults similar to discord.

Only in special cases it should require a third party config value.

The config should be changeable over the admin discord-dashboard and update in realtime without the need to change the servers

The very first time the server starts, it saves to default config in the database. The next start it will load the config from the database.

## Accessing Config
You **should not** load and cache the Config in the root of your file and it instead load the config every time you access a value:
```js
// at the top of the file import the Config file from /src/util/Config
import Config from "/../util/Config";
```
later on in your route:
```js
router.get("/", (req: Request, res: Response) => {
    // call Config.get() to get the whole config object and then just access the property you want
    const { REGISTRATION_DISABLED } = Config.get().register
});
```

``Config.get()`` returns the current config object