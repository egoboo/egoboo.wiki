Separate from ObjectProfiles which are static, the SaveGameData is for objects that are exported as save games. Thiis data used to be stored inside the ObjectProfile file, but this can quickly become confusing. I propose we separate this info into a new savedata.txt or export.txt

Spawns with this much gold:
`general.gold=15` 

What kind of armor/skin this object spawns with:
`general.armorType=0`

For perserving AI logic between save games:
`ai.content=0`

For perserving AI state machine logic between save games:
`ai.state=0`

Experience points the object has accumulated through it's adventures:
`general.experience=50`

Which experience level the object has attained:
`general.experienceLevel=1`

What random seed will be used next when the object gains a level.
`general.randomSeed=512131`

How much life points does the object spawn with:
`attribute.spawnLife`

How many mana points does the object spawn with:
`attribute.spawnMana`

List of perks the object has learned:
```
perks.known = Dodge
perks.known = Toughness
perks.known = Weapon_Mastery
```

List of quest flags the object has:
```
quest.beat = Adventurer_Starter
quest.flag = [TOUR]
quest.flag = [COBO]
quest.beat = Cobol_Palace
```