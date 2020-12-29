## FATAL ERROR (shutting down): PATH_MAIN_DATA is NULL!

SCXPM needs write access to the **svencoop/scripts/plugins/store** folder for any player data to be saved. Check your permissions for that folder.

## Server suddenly crashes even with write permissions granted

If write access is granted and a **PATH_MAIN_DATA is NULL!** server crash still occur, this means that SCXPM has maxed out storage capacity. AngelScript has a limitation that restricts how big the storage folder can get. Once this limit is reached, SCXPM can no longer write data and it will shutdown the server, even when write permissions are granted by the operating system. Luckily, said limit can be increased with the **as_file_size_quota** CVar. The default limit is 32, which should be more than enough for most cases. However, if needed, you can increase the CVar on your server.cfg until SCXPM stops complaining about it.

## 0 XP left for next level

This is a rounding error. If you are tempted to change [line 2329](https://github.com/JulianR0/CLevels/blob/034acbcbd513908fff6b85932ff89d9ee2ad2a21/src/SCXPM.as#L2329) from a **>** to a **>=**, then all you'll get will be a flood of *"You reached level X!"* every 0.5 seconds, as it will not properly calculate the next level. Just ignore it, you will level up as soon as you gain a little more XP.

## Skills are way too weak!

If you are looking for an easy to level up, powerful 1800 level SCXPM: Tough luck, it's not here. If you really want players to be that OP then edit the code and buff up the skills yourself.

The reason why this SCXPM is heavily nerfed is because I believe that XP mod is "okay, if it's properly fine tuned". That means that letting players to just breeze through maps is not a good idea either, so skills were adjusted and clamped (No more health/armor regeneration will be given to a player once it reaches 200 HP/AP, for example). Please let it be known: I did not nerf the skills out of spite.

Sorry about that rant there.

## How do I prevent XP whorers from abusing infinite health/respawning monsters?

Rule of thumb is to be cautious, as some maps needs such monsters to work properly. However, if it makes no difference whenever such monster is on the map or not, then you have two choices:

If you don't know how to use ripent, consider removing the map from your maplist. Don't let unfaithful players abuse the map for easy XP.

If you do know how to use ripent you can either remove the monster entity entirely, or set the monster's pev->takedamage to DAMAGE_NO with a trigger_changevalue. The latter is preferred as it will prevent XP whoring while at the same time leaving the map (nearly) unmodified. You can also use an external script, if you are feeling fancy.

## I cleared the objectives of an achievement, but I didn't unlock it!

All default achievements contain a "hidden" requirement that players must met to unlock the achievements. The requirement is score-based. This hidden objective has been put in place to prevent players from unlocking the achievement doing "absolutely nothing". I mean, it's an achievement for crying out loud! If you want to unlock it put some effort into it!

## Can I create new achievements for my server?

Absolutely, [see the achievements page](https://github.com/JulianR0/CLevels/wiki/Achievements#adding-new-achievements).