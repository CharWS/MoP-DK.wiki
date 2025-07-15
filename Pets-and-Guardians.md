# General Guardians
## Army of the Dead
``Melee Damage = 623 + AP/14``<br>
Scales attack speed 1:1 with player haste<br>
Inherits a combination of player hit and expertise for its own values<br>
Has specific tuning interaction if Blood specialization (see below)<br>

[AotD testing logs](https://www.warcraftlogs.com/reports/pfXQg3HRnkCNPhZD?boss=-3&difficulty=0&type=damage-done&source=1&ability=-42650)

## Raise Dead (guardian)
``Melee Damage = 998 + AP * 0.1144``<br>
Scales attack speed 1:1 with player haste<br>
Inherits a combination of player hit and expertise for its own values<br>

# Blood Specific
## Bloodworms
``Worm Damage = 686 + AP * 0.0787``<br>
## Army of the Dead
For blood there has been classic specific tuning that removes the AP scaling of Army of the Dead ghouls gain from vengeance, they continue to scale normally from other sources of AP and other stats.

## Dancing Rune Weapon

[blood test log 1](https://www.warcraftlogs.com/reports/GYxDhvX6gr29H483?boss=-3&difficulty=0&source=1&type=damage-done&start=10120096&end=11248424)<br>
[blood test log 2](https://www.warcraftlogs.com/reports/W394B6DZ7VxJ1cAL?fight=32&source=1&type=damage-done)

# Unholy Specific
## Raise Dead (pet)

![image](https://github.com/user-attachments/assets/10d2169c-982b-4ba9-8c5e-11618f7b3e99)
Using these values found ghoul's base dmg to be 996-997 with a base attack speed of 1.6 leading to the base formulas:<br>
```Ghoul Damage = 996.5 + Player or Ghoul Attack Power/14 * 1.6```<br>
```Ghoul DPS = (996.5 + Player or Ghoul Attack Power/14 * 1.6) / Ghoul Attack Speed```<br>
With ghoul inheriting attack power at a ratio of 1:1 from the player<br>
And ghoul attack speed scaling 1:1 from player haste<br>

## Summon Gargoyle
Deals shadowfrost damage that scales with unholy mastery<br>
``min gargoyle strike = (471 + (gargoyle spellpower * 0.826)) * mastery``<br>
``max gargoyle strike = (777 + (gargoyle spellpower * 0.826)) * mastery``<br>
``avg gargoyle strike = (624 + (gargoyle spellpower * 0.826)) * mastery``<br>
Where the Gargoyle's spellpower is equal to ``Attack Power * 0.7``<br>

[gargoyle testing logs](https://www.warcraftlogs.com/reports/pfXQg3HRnkCNPhZD?boss=-3&difficulty=0&type=damage-done&source=1&ability=-49206)