`/create ...`
See the dedicated page: [Creating a raid](https://github.com/hildibrand-manderville/mil-discord-bot/wiki/Creating+a+raid)

`/clone <raid-number> <new-start-time> <clone-players> [new-description]`
This creates an exact copy of an existing raid, while changing some attributes.

new-start-time: This specifies the new starting time of the **raid copy**. This does not change the time of the original raid.

clone-players: True to also clone all players that have joined the original raid, but set their status automatically to "uncertain" (regardless of server settings). False to create the raid empty. Specifying true will also immediately trigger a DM to all cloned players informing them about the automatic join, unless they have notifications disabled.

new-description: The new description of the raid. This argument is optional. If left unspecified, it will use the description of the original raid.

`/lock <raid-number> <true|false>`
Sets the specified raid to "locked" state. This will disable all joins or leaves and essentially "freeze" the setup. This will display like this:

![](https://puu.sh/HZtze.png)

`/modify <add|remove> <raid-number> <@username>`
Adds or removes a player from a given raid. This bypasses player/group limits, as well as locked state.

`/modify <edit-name|edit-description|edit-options> <new-value>`
Changes settings for an existing raid and refreshes the raid information. It will also update lodestone data (if applicable).