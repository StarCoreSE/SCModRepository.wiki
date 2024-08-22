[SCPracticeAI](https://github.com/StarCoreSE/SCModRepository/tree/main/Utility%20Mods/Stable/SCPracticeAI) is a mod that lets us spawn ships (prefabs) to fight against. These ships need some minimal setup with Keen Automaton blocks in order to be given their AI.

***
WARNINGS
- do not have FocusFire on your grid's turrets, Keen Automaton AI blocks don't actually lock on
***


1. Load your [StarCore build world](https://steamcommunity.com/sharedfiles/filedetails/?id=3075947841) in Offline Singleplayer.

<img src="https://github.com/user-attachments/assets/960e7d1d-9b28-4bc0-a0a7-385d859cdf5a" alt="image" width="500">

2. Grab a StarCore ship (preferably <=8750 Battle Points) that you want to submit to the pool.

3. Use your spectator camera to cut out a 2x1 area that's well protected. 

4. Paste the BasicAI blueprint inside of it. **MAKE SURE IT'S FACING FORWARD**

<img src="https://github.com/user-attachments/assets/197de5f2-3ec2-4e74-85f7-c6f5453d3fe1" alt="image" width="500">

5. Go into your ship's terminal and set the range on the AI Offensive block to something reasonable. Close range for brawling ships, long range for sniping ships, etc.

<img src="https://github.com/user-attachments/assets/ea8162b8-7247-4907-b1a2-2fab392fcf1a" alt="image" width="500">

6. Name the grid something useful and short, such as [name][points]AI.

<img src="https://github.com/user-attachments/assets/2cd084c4-fa9d-489a-a13e-a9f90da3ce0b" alt="image" width="500">

7. `CTRL + C` your grid to copy it into your clipboard.

8. Press `F11`.

9. Click "Export clipboard to file".

![image](https://github.com/user-attachments/assets/8a9889f0-f05b-4be4-a2c5-750cba28ce1e)

10. Navigate to `%APPDATA%/SpaceEngineers/Export`.

![image](https://github.com/user-attachments/assets/e936866f-c519-428c-a7a1-f3ca87f83d20)

11. Grab the .sbc file that generates.

12. Post it in the Discord's [Prefab Submission Thread](https://discord.com/channels/855480694137946153/1264814137343606835)

***

### Advanced

The above guide only uses the AI Flight and the AI Offensive block from Keen's Automatons Update; it can only point the grid and move it and lock on with WeaponCore weapons. Note the limitations that WeaponCore has with these.

[WeaponCore Automaton Update Key Notes](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Automaton-Update-Key-Notes)

If you want your AI ship to do something fancy like activate an afterburner, use a blink drive, etc., you'll need to use some combination of Timer Blocks or Event Controllers.

[Automaton Wiki](https://spaceengineers.wiki.gg/wiki/Automaton)
