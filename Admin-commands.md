Server admins can use the `.xp_help` console command to display these commands at any time.

## .xp_addxp
Params: **[Name] [Amount]**

Gives XP to a player.

## .xp_removexp
Params: **[Name] [Amount]**

Takes XP away to a player.

This will reset the player's skills.

## .xp_setlvl
Params: **[Name] [Value]**

Sets a player's level.

If new level is lower than old level, skills will be reset.

## .xp_addmedal
Params: **[Name] [Amount]**

Give medals to a player.

## .xp_removemedal
Params: **[Name] [Amount]**

Take medals away from a player.

This will reset the player's special skills.

## .xp_giveamp
Params: **[Name] [Level] [Duration]**

Gives (or takes) an XP multiplier to a player.

A level and duration of `0` will remove the multiplier.

Level 1 means 2x XP. Level 2 means 3x XP. And so on...

A letter must be appended at the end of the duration, that means how long should the multiplier last. Use `m` for minutes, `h` for hours, or `d` for days. Examples:

`30m` for 30 minutes
`4h` for 4 hours
`7d` for 7 days

Full example:

`.xp_giveamp Player 1 5d` Gives a 2x multiplier for 5 days to "Player".

## .xp_givepi
Params: **[Name] [Value] [Title] [Description]**

Give an XP Modifier to a player.

Value is how much % should XP gain increase for the player. Can be negative for a penalty, or zero for an honorific mention.

Title is the name of the modifier that will be shown on the menu.

Description is the text that will be displayed when inspected on the menu. Use `!n` to go to the next line. **NOTE:** While the description can be as long as you want, the console has a limit of 127 characters. Meaning that any extra letters that you add beyond it will be truncated. If giving XP Modifiers from the console, try to keep the descriptions as short as possible.

## .xp_setadata
Params: **[Name] [Achievement ID] [Unlock] [Give Reward]**

Locks or unlocks an achievement to a player.

[https://github.com/JulianR0/CLevels/wiki/Achievements][See achievements page for the IDs.]]

Set unlock to `1` to unlock the achievement. `0` to lock it again.

If Give Reward is `1`, the achievement's reward will be given to the player (if it has one). Otherwise, the achievement will be unlocked without giving anything.

If both Unlock and Give Reward parameters are skipped, the achievement status will be shown instead. You can use this to see if the selected ID is correct, and if the player already has said achievement or not.

## .xp_set_xpgain
Params: **[Value]**

Changes the map's XP gain on the fly. Decimals accepted. `0` to disable XP gain.

This command is only available for server owners (Gold admin icon).
