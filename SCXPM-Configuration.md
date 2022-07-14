By coping the file **scxpm_mapsettings.ini** from the **cfg** folder to **svencoop/scripts/plugins** you can configure how SCXPM works on certain maps. You can use this to, for example, turn off SCXPM on one or more maps.

The file itself contains a very brief explanation on how to configure maps. For a more detailed explanation, read on.

## Comments

All lines that start with `;` are considered a comment and will be ignored by the plugin. If the file gets too long you may use this to add small notes or markers to organize map settings.

Empty lines are also ignored, so you can leave one or more blank lines to act as a separator.


***
The plugin parses lines in the following format:

**[Map] [Settings] [XP Gain] (#ID of allowed achievement)**

* **Map:** Mapname to apply settings to. Enter here the filename of the map, without the .BSP extension. Mapnames are **NOT** case sensitive.
* **Settings:** How should the SCXPM behave on this map, see below for all options. You can stack multiple settings with the `|` symbol.
* **XP Gain:** How easy or hard is to level up. Default is 1.00. A value of 0.00 fully disables XP gain on this map.
* **#ID of allowed achievement**: If the map is running on **SINGLE_ACHIEVEMENT** setting, this will define the only achievement that can be done on this map. See achievements page.

## DEFAULT

The plugin will run with no modifications. If a map is not located on the settings file, this will be the default behavior.

## DISABLED

The plugin will temporarily shut itself off on this map. No HUD, no skills, no XP, or other functionality will be enabled. The spectate command, however, will still be available. If you don't want this, add NO_SPECTATE as well.

## NO_EVENT

An unmodified copy of this plugin has three time based events: Happy Hours, Runaway Time and Engage Mode. Using this setting prevents said events from getting activated, they will not occur as long as the map is active.

## NO_ACHIEVEMENTS

No achievements can be unlocked on this map. The Achievement Handler will still run (if it is), but it will have no effect on the main plugin. This has no effect if achievements are globally disabled.

## SINGLE_ACHIEVEMENT

Only THIS achievement can be unlocked on this map. Where THIS is the achievement #ID specified above. This has no effect if achievements are globally disabled.

## NO_SKILLS

Disables all basic and special skills on this map. This means that players will have no regenerations, no anti-gravity, or any other skill that exists in the plugin. This also disables handicaps. Useful if you don't want SCXPM to break maps yet still allow players to level up or unlock achievements.

## DELAYED_XP

By default, players gains XP as soon as their score goes up. With this setting, all XP that a player gains will be "withheld" and a new HUD element that displays: "You will gain/lose <x> XP at mission end" will be shown instead.

You must ripent the map and add a special entity to give the XP back to the player.

```
"origin" "0 0 0"
"target" "<TARGET>"
"targetname" "entity_name_goes_here"
"spawnflags" "<SPAWNFLAGS>"
"classname" "scxpm_give_xp"
```

Replace \<TARGET\> with either **!all** for all players or **!activator** for only the one who activates the entity. If needed, you can also specify a **targetname**, and all players who match said targetname will retrieve the XP.

A spawnflags of **0** makes the entity reusable. If you want the XP to be given only once, set spawnflags to **1**.

## NO_SPECTATE

SCXPM has an integrated spectator mode. By using the `/spectate` chat command while dead, players can enter and leave observer mode at will. Depending on how the server is configured, or how the map has been built, this might break some maps. Adding this setting will disallow players from entering/leaving observer mode using the chat command. You might want to experiment with this.

Keep in mind that server administrators can still use the `/spectate` command regardless if this setting is used or not.

## ALLOW_HANDICAPS

By default, handicaps cannot be activated if NO_SKILLS is used. Adding this setting makes an exception to this rule and allows players to activate handicaps, even if the skills has been disabled.

## ALLOW_PVP_SCORE

Due to the friendly fire handicap, players do not earn score when they kill another player. If the map however IS a PvP-based map you will want to use this setting to allow score to be given on player kills. I do not know why would you want SCXPM to be enabled on a PvP map (unless you are using NO_SKILLS), but you do you.

## NO_ANTIGRAV

The Anti-Gravity Device skill might cause unwanted skips or downright map breakages. If you only want to disable the anti-gravity skill, use this setting to prevent players from jumping too high and do... questionable stuff.

## ENABLE_FF

This enables friendly fire for all players on the map, even if they don't have said handicap active. I hope you only use this on PvP maps.

**HANDLE WITH CARE!** Friendly fire is known to promote griefing! Server admins can set the `mp_friendlyfire` CVar to `-1` to forcefully disable friendly fire if it becomes too problematic.

## NO_HANDICAPS

The opposite of ALLOW_HANDICAPS. This disables handicaps if skills are ENABLED.

## HIDE_HUD

The map will start with the SCXPM hud disabled. The map (or a script) must create a `scxpm_hide_hud` entity to enable it again. As a mapper or server operator, you can do this via `trigger_createentity`.

Example entity:
```
"origin" "0 0 0"
"targetname" "toggle_hud"
"m_iszCrtEntChildClass" "scxpm_hide_hud"
"classname" "trigger_createentity"
```

Then trigger `toggle_hud` whenever needed to enable/disable SCXPM hud. Alternatively, if you have cheat access, the `create scxpm_hide_hud` cheat command will do enough.

## OVERPOWER

Normal Sven Co-op's behaviour is to slowly fade excess health and armor back into their respective limits. For example, if you have 150 health, the game will slowly decay it into 100.

Using this setting will allow the "Strength" and "Superior Armor" skills to increase the player's maximum health and armor. This means that your 150 health will stay at 150 instead of going down.