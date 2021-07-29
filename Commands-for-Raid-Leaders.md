`/create ...`
See the dedicated page: [Creating a raid](https://github.com/hildibrand-manderville/mil-discord-bot/wiki/Creating+a+raid)

`/lock <raid-number> <true|false>`
Sets the specified raid to "locked" state. This will disable all joins or leaves and essentially "freeze" the setup. This will display like this:

![](https://puu.sh/HZtze.png)

`/modify <add|remove> <raid-number> <@username>`
Adds or removes a player from a given raid. This bypasses player/group limits, as well as locked state.

`/modify <edit-name|edit-description|edit-options> <new-value>`
Changes settings for an existing raid and refreshes the raid information. It will also update lodestone data (if applicable).