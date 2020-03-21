**Q01: The HUD throws errors/is invisible. TTT2 is so bugged!**<br>
A: It seems like you are using an incompatible addon on your server. We added an addonchecker that lists all incompatible addons in the serverconsole upon server start. Additionally it recommends an alternative in most cases. [It looks like this](https://cdn.discordapp.com/attachments/495532865191411714/557222547683409931/unknown.png).

**Q02: I want to use "Town of Terror"/"TTT Totem". How?**<br>
A: You can't. And you don‘t need it. TTT2 is provided with a lot of more features than TOT has.

**Q03: The round does not start, you idiots! Fix this shit!**<br>
A: Make sure you have the damagelogs patch installed, this isn't a problem of TTT2, it's based on a GMOD update.

**Q04: I want to sprint on shift without activating the team voice chat.**<br>
A: TTT (and TTT2 respectively) uses the  Garrys Mod sprint feature keybind for the voicechat since vanilla TTT has no sprint by default. Switch the sprint bind in Garrys mod from shift to something else to free up this key. We might add a new bind for the voice chat at a later point, but for now it's the same as in vanilla TTT.

**Q05: I have an error, but it has spammed my console so I can't copy it.**<br>
A: Please send us your full log. In many cases some errors are caused by previous errors. You can get the full log when you add `-condebug` to the GarrysMod start options in Steam. The log will be saved in `GarrysMod/garrysmod/console.log`. [[source]](https://steamcommunity.com/app/4000/discussions/1/1698293068431221842/)

**Q06: The server does not work, there's an error with a 'TipIndex'!**<br>
A: This problem is caused by damagelogs. There is a fixed version available [here](https://github.com/Alf21/tttdamagelogs/releases). Check out this issue for more information: https://github.com/Alf21/TTT2/issues/331

**Q07: Everything works fine, but no special roles are selected!**<br>
A: This problem might be caused by damagelogs. There is a fixed version available [here](https://github.com/Alf21/tttdamagelogs/releases). The _Pointshop2 ttt role tickets plugin_ interferes also with the TTT2 role selection system and is therefore not usable.

**Q08: Some ConVars in ULX do not save. What's wrong?**<br>
This could have many reasons. First, make sure that you shut down your server in a correct way since convars are only saved on server shutdown. Secondly make sure that you don't have the convars defined in your `server.cfg` file. At last, convars defined in the [gamemode file](https://github.com/TTT-2/TTT2/blob/master/gamemodes/terrortown/terrortown.txt) are always overwritten by this file. Modify the file or defines these convars in the `server.cfg` file for now until this is reworked.

**Q09: My version is outdated even though I have subscribed to it in the workshop.**<br>
A: This is a common steam caching problem. The solution is easy. You have to delete the contents of the `garrysmod/cache/` and `steam_cache/content/4000` folder.

**Q10: I'm unable to open the shopeditor even tough I'm a super admin.**<br>
A: You have to be admin since superadmin is an ULX rank. You can have both ranks at the same time though.

**Q11: Weapon pickup only works in certain situations and only if I stand really close to the weapon.**<br>
A: This problem is caused by different weapon models for client and server. The most common cause is an outdated CS:S content pack on the client, while the server has new CS:S content mounted. The best solution is to buy CS:S.

**Q12: Player models get reset at death or in other situations.**<br>
A: This is because TTT2 has its own model system used by our roles for example. If you want to use your own system, set the convar `ttt_enforce_playermodel` to `0`.