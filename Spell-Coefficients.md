For non-normalized weapon strikes take:<br>
```(base weapon damage + (base weapon speed * AP/14)) * weapon strike scaler * other mods```<br><br>
For normalized weapon strikes take:<br>
```((base weapon damage + base ability damage) + (X * AP/14)) * weapon strike scaler * other mods```<br>
If a weapon strike has a coefficient as well such as Rune Strike its formula would be:<br>
```((base weapon damage + base ability damage + AP * coefficient) + (X * AP/14)) * weapon strike scaler * other mods```<br>
where X is:<br>
2.4 for 1h weapons<br>
3.3 for 2h weapons<br><br>
For coefficient scaling abilities take:<br>
``(base ability damage + (AP * coefficient)) * mastery * other mods``

# Blood

|Spell Name|Base Dmg|Weapon Scaler|Coefficient|
|---|:-:|:-:|:-:|
|DRW Melee|   |   |   |
|DRW Blood Plague|   |   |   |
|Blood Parasite|   |   |   |
|Blood Boil|3859|   |0.11|
|Death Strike|499|185%|   |
|Rune Strike|   |200%|0.1|
|Heart Strike|545|105%|   |
|Death and Decay Tick|26|   |0.064|
|Soul Reaper Hit|   |130%|   |
|Soul Reaper Tick|60,000|   |1.2|
|Blood Plague Tick|196|   |0.158|
|Frost Fever Tick|166|   |0.158|
|Plague Strike|466|100%|   |
|Death Coil|929|   |0.514|

## Naked testing logs

[naked blood test logs](https://www.warcraftlogs.com/reports/ZP1gKA6QRC9TnLB7?fight=last&type=damage-done&source=2)
![naked blood](https://github.com/user-attachments/assets/787318dd-9a98-4208-bbf8-6d3cbc69f749)

## With Gear testing logs

[geared blood test logs](https://www.warcraftlogs.com/reports/h1JpZMdaCDzBc7Fr?fight=last&type=damage-done&source=2)
![gear blood](https://github.com/user-attachments/assets/fc393eeb-3d34-4fa9-904b-d90c5b9879b7)

# Frost

|Spell Name|Base Dmg|Weapon Scaler|Coefficient|
|---|:-:|:-:|:-:|
|Frost Strike|   |115%|   |
|Frost Strike Off-hand|   |115%|   |
|Howling Blast|573|   |0.848|
|Obliterate|   |250%|   |
|Obliterate Off-hand|   |250%|   |
|Frost Fever Tick|166|   |0.158|
|Blood Plague Tick|196|   |0.158|
|Plague Strike|466|100%|   |
|Plague Strike Off-hand|466|100%|   |

Howling blast's base damage and coefficient are notably scaled up by 1.15 as a result of a patch 5.4.0 tuning hotfix it received, so could also model the spell as 487 base damage with a 0.738 coefficient and a 1.15 damage multiplier. This would better match how the spell is coded in game.

## Naked testing logs

[naked frost test logs](https://classic.warcraftlogs.com/reports/8WHpNcadbhLqz1mG?fight=20&type=damage-done&source=7)
![image](https://github.com/user-attachments/assets/b8b976b6-2e8c-46c2-a710-98fd226c4361)

## With gear testing logs

[geared frost test logs](https://classic.warcraftlogs.com/reports/8WHpNcadbhLqz1mG?fight=11&type=damage-done&source=7&start=4284934&end=4623349)
![image](https://github.com/user-attachments/assets/7a1bd4da-6c41-47b0-ba8c-48808011c4fb)

# Unholy

|Spell Name|Base Dmg|Weapon Scaler|Coefficient|
|---|:-:|:-:|:-:|
|Death Coil|954|   |0.514|
|Blood Boil|3859|   |0.11|
|Scourge Strike Physical|597|135%|   |
|Blood Plague Tick|196|   |0.158|
|Frost Fever Tick|166|   |0.158|
|Festering Strike|540|200%|   |
|Death and Decay Tick|26|   |0.064|
|Plague Strike|466|100%|   |

## Naked testing logs

[naked unholy test logs](https://www.warcraftlogs.com/reports/h8pvVPCj14cLB6FN?fight=last&pins=2%24Off%24%23244F4B%24auras-gained%24-1%240.0.0.Any%243538154.0.0.DeathKnight%24true%240.0.0.Any%24true%2457330%24false%24true&type=damage-done&source=2)
![naked unholy](https://github.com/user-attachments/assets/71a77708-5963-43fc-8884-96767bedb74c)

## With gear testing logs

[geared unholy test logs](https://www.warcraftlogs.com/reports/xTH8wvraC7PkWzBL?fight=last&type=damage-done&source=2)
![gear unholy](https://github.com/user-attachments/assets/12f8c5e1-8378-42e0-968a-71eef29bec81)
