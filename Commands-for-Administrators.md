`/delete <raid-number>`

This will completely wipe a raid from existence, including its bot message. Use this instead of just deleting the bot post.

`/soption maybe <true|false>`

This allows or disallows the `join as uncertain` and `/joinmaybe` functions.

`/soption auto-lock <time|-1>`

Sets the amount of minutes before raid start when a raid should be automatically locked. Use -1 to disable. Default is 0 minutes (right at raid start).

`/soption allow-unknown-raids <true|false>`

Sets whether only duties that can be recognized from lodestone can be used, or if you also want to allow custom raids. These will not have information added, and appear like this:

![](https://puu.sh/HZtD4.png)

`/soption notification-reminder <time|0>`

Sets the amount of minutes before raid start when a DM is sent to all members in a raid. These messages differ if they're joined, a backup or signed up as "maybe". Default is 5 minutes. Use 0 to disable. This feature can also be disabled for individual raids by using the "no-notifications" setting.

![](https://puu.sh/HZtEn.png)

```
/soption set-creator-role [@role]
/soption set-raid-leader-role [@role]
/soption set-administrator-role [@role]
```

These commands set the roles for [creators](https://github.com/hildibrand-manderville/mil-discord-bot/wiki/Creating-a-raid), [raid leaders](https://github.com/hildibrand-manderville/mil-discord-bot/wiki/Commands-for-Raid-Leaders) and administrators. If a role is left __blank__, it will allow these commands for __nobody__. The server owner always has access to all commands.

`/soption set-raidlist-channel [list-channel] [post-channel]`

This allows you to use a channel for displaying a list of currently active raids. This channel should be read only for everyone to have a quick overview about currently open raids. Leave blank to disable. The additional argument `post-channel` also allows you to add a direct link to the channel where the raids themselves can be found (the channel where `/create` is used in)

**Requires the bot to have "send messages" permission in `list-channel`!**

![](https://puu.sh/I7Fbt.png)

`/soption server-icon-shows-raids <true|false>`

`/soption set-role-for-notifications [role]`