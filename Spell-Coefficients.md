For non-normalized weapon strikes take:<br>
```(base weapon damage + (base weapon speed * AP/14)) * weapon strike scaler * other mods```<br><br>
For normalized weapon strikes take:<br>
```((base weapon damage + base ability damage)(X * AP/14)) * weapon strike scaler * other mods```<br>
If a weapon strike has a coefficient as well such as Rune Strike its formula would be:<br>
```((base weapon damage + base ability damage + AP * coefficient)(X * AP/14)) * weapon strike scaler * other mods```<br>
where X is:<br>
2.4 for 1h weapons<br>
3.3 for 2h weapons<br><br>
For coefficient scaling abilities take:<br>
``(base ability damage + (AP * coefficient)) * mastery * other mods``

# Blood
## Naked
|Spell Name|Base Dmg|Avg Dmg|Min Dmg|Max Dmg|Attack Power|Coeff|
|---|---|---|---|---|---|---|
|DRW Melee|   |1830.4|1296|2542|674|   |
|DRW Blood Plague|   |309.5|309|310|674|   |
|Blood Parasite|   |480.5|480|481|674|   |
|Blood Boil|3249|4297.1|3919|4746|674|   |
|Death Strike|499+185%|1125.9|1123|1129|674|   |
|Rune Strike|300%|307.3|305|310|674|0.1|
|Heart Strike|459|487.6|486|489|674|   |
|Death and Decay|26|69.1|69|70|674|0.064|
|Soul Reaper|130%|130.4|130|131|674|   |
|Melee|8-12|100.5|99|102|674|   |
|Blood Plague|166|303.6|303|304|674|   |
|Plague Strike|466+100%|412.8|411|414|674|   |
|Death Coil|929|1275.5|1275|1276|674|0.514|
|   |   |   |   |   |674|   |


https://www.warcraftlogs.com/reports/ZP1gKA6QRC9TnLB7?fight=last&type=damage-done&source=2
![naked blood](https://github.com/user-attachments/assets/787318dd-9a98-4208-bbf8-6d3cbc69f749)

## Geared
|Spell Name|Base Dmg|Avg Dmg|Min Dmg|Max Dmg|Attack Power|Coeff|
|---|---|---|---|---|---|---|
|DRW Melee|   |2301|2301|2301|12780|   |
|DRW Blood Plague|   |2260.7|2260|2261|12780|   |
|Blood Parasite|   |1099.3|1099|1100|12780|   |
|Blood Boil|3249|5713.6|5414|6026|12780|   |
|Death Strike|499+185%|5933.7|5931|5937|12780|   |
|Rune Strike|300%|5596.2|5593|5599|12780|0.1|
|Heart Strike|459|2436.9|2436|2438|12780|   |
|Death and Decay|26|843.9|843|844|12780|0.064|
|Soul Reaper|130%|2324.9|2323|2326|12780|   |
|Melee|8-12|1788.3|1787|1790|12780|   |
|Blood Plague|166|2216.1|2216|2217|12780|   |
|Plague Strike|466+100%|2270.4|2268|2271|12780|   |
|Death Coil|929|7498|7498|7498|12780|0.514|
|   |   |   |   |   |12780|   |


https://www.warcraftlogs.com/reports/h1JpZMdaCDzBc7Fr?fight=last&type=damage-done&source=2
![gear blood](https://github.com/user-attachments/assets/fc393eeb-3d34-4fa9-904b-d90c5b9879b7)

# Frost
## Naked
|Spell Name|Base Dmg|Avg Dmg|Min Dmg|Max Dmg|Attack Power|Mastery|Coeff|
|---|---|---|---|---|---|---|---|
|Frost Strike|115%|286.6|264|272|741|16%|   |
|Frost Strike Off-hand|115%|135.1|133|138|741|16%|   |
|Howling Blast|573|1394|1393|1394|741|16%|0.848|
|Obliterate|250%|284.3|284|287|741|16%|   |
|Obliterate Off-hand|250%|142.9|141|145|741|16%|   |
|Frost Fever|166|328.4|328|329|741|16%|0.158|
|Blood Plague|166|314.1|314|315|741|16%|0.158|
|Plague Strike|466+100%|405.4|404|406|741|16%|   |
|Plague Strike Off-hand|466+100%|202.5|202|203|741|16%|   |
|   |   |   |   |   |   |   |   |


https://classic.warcraftlogs.com/reports/8WHpNcadbhLqz1mG?fight=20&type=damage-done&source=7
![image](https://github.com/user-attachments/assets/b8b976b6-2e8c-46c2-a710-98fd226c4361)

## With Gear
|Spell Name|Base Dmg|Avg Dmg|Min Dmg|Max Dmg|Attack Power|Mastery|Coeff|
|---|---|---|---|---|---|---|---|
|Frost Strike|115%|15604|19350.7|22746|18432|16%|   |
|Frost Strike Off-hand|115%|7810|9469.4|11096|18432|16%|   |
|Howling Blast|573|18795.5|18795|18796|18432|16%|0.848|
|Obliterate|250%|16382|19240.8|21594|18432|16%|   |
|Obliterate Off-hand|250%|8221|10118.4|11904|18432|16%|   |
|Frost Fever|166|3570|3570.8|3571|18432|16%|0.158|
|Blood Plague|166|3109|3109.3|3110|18432|16%|0.158|
|Plague Strike|466+100%|5728|6458.0|7394|18432|16%|   |
|Plague Strike Off-hand|466+100%|2828|3342.6|3998|18432|16%|   |
|   |   |   |   |   |   |   |   |


https://classic.warcraftlogs.com/reports/8WHpNcadbhLqz1mG?fight=11&type=damage-done&source=7&start=4284934&end=4623349
![image](https://github.com/user-attachments/assets/7a1bd4da-6c41-47b0-ba8c-48808011c4fb)


# Unholy
## Naked Test
|Spell Name|Base Dmg|Avg Dmg|Min Dmg|Max Dmg|Attack Power|Mastery|
|---|---|---|---|---|---|---|
|Death Coil|954|1621.7|1621|1622|822|20%|
|Blood Boil|3249|4825.4|4447|5192|822|20%|
|Scourge Strike|597+135%|703.3|701|705|822|20%|
|Blood Plague|166|627.8|627|628|822|20%|
|Frost Fever|140|473.5|473|474|822|20%|
|Festering Strike|540+200%|966.9|965|969|822|20%|
|Death and Decay|26|94.3|94|95|822|20%|
|Plague Strike|466+100%|450.5|435|454|822|20%|
|Melee|8-12|121|120|123|822|20%|
|   |   |   |   |   |822|20%|
|   |   |   |   |   |822|20%|
|   |   |   |   |   |822|20%|
|   |   |   |   |   |822|20%|

https://www.warcraftlogs.com/reports/h8pvVPCj14cLB6FN?fight=last&pins=2%24Off%24%23244F4B%24auras-gained%24-1%240.0.0.Any%243538154.0.0.DeathKnight%24true%240.0.0.Any%24true%2457330%24false%24true&type=damage-done&source=2
![naked unholy](https://github.com/user-attachments/assets/71a77708-5963-43fc-8884-96767bedb74c)
## Gear Test
|Spell Name|Base Dmg|Avg Dmg|Min Dmg|Max Dmg|Attack Power|Mastery|
|---|---|---|---|---|---|---|
|Death Coil|954|11701.6|11701|11702|10918|20%|
|Blood Boil|3249|6956.8|6456|7312|10918|20%|
|Scourge Strike|597+135%|4087|4085|4089|10918|20%|
|Blood Plague|166|5585.1|5585|5586|10918|20%|
|Frost Fever|140|4604.9|4604|4605|10918|20%|
|Festering Strike|540+200%|5980|5978|5982|10918|20%|
|Death and Decay|26|1349.4|1349|1350|10918|20%|
|Plague Strike|466+100%|3059.2|3058|3061|10918|20%|
|Soul Reaper|130%|3119.6|3118|3121|10918|20%|
|Melee|8-12|2399.5|2398|2401|10918|20%|
|   |   |   |   |   |10918|20%|
|   |   |   |   |   |10918|20%|
|   |   |   |   |   |10918|20%|

https://www.warcraftlogs.com/reports/xTH8wvraC7PkWzBL?fight=last&type=damage-done&source=2
![gear unholy](https://github.com/user-attachments/assets/12f8c5e1-8378-42e0-968a-71eef29bec81)
