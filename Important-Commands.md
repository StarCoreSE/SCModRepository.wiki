**Standalone Universal GameMode Architecture (SUGMA)™**

``/sc start {gamemode}`` - start the match

``/sc end`` - end the match and select a winner

``/sc shields`` - recharge all shields in the world

``/sc auto`` - balance players & their ships between teams

``/sc pause`` stops all grids on the server.

``/sc clearboard`` deletes all player grids on the server, ends the match, and returns players to the respawn screen.

**AdvancedBlockSwapper**

``/bs Subtype1 Subtype2`` - swap Subtype1 block with Subtype2

**Block Culling**

``/bcenable`` - enables Block Culling (persistent)

``/bcdisable`` - disables Block Culling (persistent)

``/bcdebug`` - starts a blockculling debug log in your client's storage directory

**Modular Assemblies**

``!md help`` - show all commands

**SETacView**

``/coordwriter start`` - begin recording coordinates of grids

``/coordwriter stop`` - stops coordinate recording and outputs to the server's world storage 


**WCRadar**

``/radar hide`` toggle off the HUD radar (lines from your ship, boxes around targets) 


**MultiplayerPredictionSwitcher**

``/toggleprediction`` toggle ON/OFF client prediction. Default off. You [probably shouldn't turn it on.](https://steamcommunity.com/sharedfiles/filedetails/?id=3032417765)

**SCPracticeAI**

``/spawntarget [prefab name]`` spawn a test grid to shoot

``/spawnbattle [number]`` spawn random AI on the red or blue team that will shoot each other.

``/spawnblueteam [number]`` and ``/spawnredteam [number]`` spawn some AI on respective teams

**SCEntityCover**

``/spawncover`` spawn randomized blockers

``/spawncolorcover`` spawn colorized blockers


**System Highlight**

``/hlconv`` : Highlights Conveyors

``/hlthrust`` : Highlights Thrusters

``/hlpower`` : Highlights Power

``/hlweapon`` : Highlights Weapons

``/hlcustomadd`` : Adds Blocks to Current Highlight | Accepts SubtypeIDs and a Color Ex: ``/hlcustomadd MySubtypeID Green``

``/hlhelp`` : Lists this information in the Ingame Chat Window

``/hlcolorhelp`` : List of Colors Supported by ``/hlcustomadd``

``/hlclear`` : Removes Active Highlight

``/hldamage`` : Highlights All Non-Functional Blocks

``/hldebug``: Toggles Debug Mode


**Misc Commands**

``/wc`` to view weaponcore options

``/ds`` to view shield options

``!claim`` to properly transfer ownership of a grid. Please use it. 

``!restart 0 false`` To restart the server.

To see the current uptime of the server use ``!uptime``

To see a list of all available commands use ``!longhelp``

