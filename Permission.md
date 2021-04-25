To get the permission for a guild member import the ``getPermission`` from ``fosscord-server-util``.
```ts
import { getPermission } from "fosscord-server-util"
```
The first argument is the userid the second the guildid and the third channelid if you want to receive the permission for a certain channel.
```ts
getPermission(user_id: string, guild_id: string, channel_id?: string): Promise<Permissions>;
```
### Example
```ts
const perms = await getPermission(req.userid, guild_id);
if (perms.has("MANAGE_GUILD")) {
    ...
}
```