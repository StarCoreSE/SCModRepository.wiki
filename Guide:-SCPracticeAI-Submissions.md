[SCPracticeAI](https://github.com/StarCoreSE/SCModRepository/tree/main/Utility%20Mods/Stable/SCPracticeAI) is a mod that lets us spawn ships (prefabs) to fight against. These ships need some minimal setup with Keen Automaton blocks in order to be given their AI.

1. Load your [StarCore build world] in Offline Singleplayer.

<img src="https://github.com/user-attachments/assets/960e7d1d-9b28-4bc0-a0a7-385d859cdf5a" alt="image" width="500">

2. Grab a StarCore ship (preferrably <=8750 Battle Points) that you want to submit to the pool

3. Use your spectator camera to cut out a 2x1 area that's well protected. 

4. Paste the BasicAI blueprint inside of it.  **MAKE SURE IT'S FACING FORWARD**

![image](https://github.com/user-attachments/assets/197de5f2-3ec2-4e74-85f7-c6f5453d3fe1)

5. Go into your ship's terminal and set the range on the AI Offensive block to something reasonable. Close range for brawling ships, long range for sniping ships, etc.

![image](https://github.com/user-attachments/assets/ea8162b8-7247-4907-b1a2-2fab392fcf1a)

6. Name the grid something useful and short, such as [name][points]AI

![image](https://github.com/user-attachments/assets/2cd084c4-fa9d-489a-a13e-a9f90da3ce0b)

6. `CTRL + C` your grid to copy it into your clipboard

7. Press `F11`

8. click "Export clipboard to file"

9. Navigate to `%APPDATA%/SpaceEngineers/Export`

10. Grab the .sbc file that generates

11. Post it in the 

***

### Advanced

The above guide only uses the AI Flight and the AI Offensive block from Keen's Automatons Update, it can only point the grid and move it and lock on with WeaponCore weapons. Note the limitations that WeaponCore has with these.

https://github.com/Ash-LikeSnow/WeaponCore/wiki/Automaton-Update-Key-Notes

If you want your AI ship to do something fancy like activate an afterburner, use a blink drive, etc. you'll need to use some combination of Timer Blocks or Event Controllers.

https://spaceengineers.wiki.gg/wiki/Automaton 