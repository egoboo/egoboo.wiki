Each object in the game has a data.txt file that describes the ObjectProfile of a given game object. This page will document the meaning of each field and a suggested new name for it. The idea is to convert all old data files into the following new pattern:
```
ValueName = value
``` 


***


### Object slot number ( 0 to 63, don't use twice ) : -1
Slot numbers are **deprecated**. These are normally calculated dynamically now. But we still need them for some old AI scripts that depend specific Profiles to have a given ID.

`general.overrideProfileID`

Zefz> Note: I think it would make more sense to update the script of these wierd objects instead of keeping the old slot number system. 
Example:
```
tmpargument = "moduletool.obj"
SpawnExactObject
```

### Object class name ( use underscore for spaces ) : Cobol
A descriptive name of the Profile class type. E.g Troll, Guard, Adventurer, etc. as opposed to "Thog", "Frank" or "Luggy".

`general.className`

### Object is lit uniformly ( TRUE or FALSE )   : FALSE
This affects how the model is rendered. It has something to do with lighting.

`model.litUniformly`


### Maximum ammo ( 0 for doesn't matter )       : 0
The maximum usages of this object how maximum stack size. Examples: Number of potions in stack, arrows remaining for a crossbow or charges in a wand.

`ammo.max`

### Starting ammo ( 0 for doesn't matter )      : 0
The base ammo this object spawns with. This could arguably be save game data, but some object use this field for stacking so it needs to be in the profile.

`ammo.base`

### Gender ( MALE or FEMALE or OTHER )      : RANDOM
Gender of the character.

`general.gender`

### Life point bar color ( 0 to 5, 1 is red )   : 1
Which row in basicdat/bars.png to use for lifebars. We could change this to become a more sensible value like RED, PURPLE or WHITE.

`graphics.lifeColour`

### Mana point bar color ( 0 to 5, 5 is purple )    : 5
Which row in basicdat/bars.png to use for manabars. We could change this to become a more sensible value like RED, PURPLE or WHITE.

`graphics.manaColour`

### Life points ( eg. 3-5 )             : 4-8
How much life this Object has.

`attribute.life`

### Life points increase per level ( eg. 1-3 )  : 1-2
Life increase per level

`attribute.lifeGainPerLevel`

### Mana points ( eg. 0-0 )             : 2
How much mana this object has. Used for magic.

`attribute.mana`

### Mana points increase per level ( eg. 1-1 )  : 0
Mana increase per level

`attribute.manaGainPerLevel`

### Mana return rate ( eg. 0-1 )            : 0
Mana regeneration per second.

`attribute.manaRegeneration`

### Mana return increase per level ( eg. 0-1 )  : 0
Mana regeneration increase per level

`attribute.manaRegenerationGainPerLevel`

### Mana flow rate ( eg. 0-1 )          : 0
How powerful your magic is. How long you can charge stuff.

`attribute.spellPower`

### Mana flow increase per level ( eg. 0-1 )    : 0
Spell power increase per level.

`attribute.spellPowerGainPerLevel`

### Strength ( eg. 3-18 )               : 4-7
Renamed to Might.

`attribute.might`

### Strength increase per level ( eg. 0-1 )     : 0-1
`attribute.mightGainPerLevel`

### Wisdom ( eg. 3-18 )             : 4-7
**Deprecated. Can be removed.**

### Wisdom increase per level ( eg. 0-1 )       : 0
**Deprecated. Can be removed.**

### Intelligence ( eg. 3-18 )           : 5-10
Renamed to intellect. Replaces both Wisdom and Intelligence.

`attribute.intellect`

### Intelligence increase per level ( eg. 0-1 ) : 0-1
`attribute.intellectGainPerLevel`

### Dexterity ( eg. 3-18 )              : 20-24
Renamed to Agility.

`attribute.agility`

### Dexterity increase per level ( eg. 0-1 )    : 0-2
`attribute.agilityGainPerLevel`

### Size ( eg. 1.0 )                : 1.0
Model render scaling. Also affects physical attributes like collision and weight.

`model.size`

### Size increase per level ( eg. 0.05 )        : 0.02
**Deprecated. Can be removed**. Size increase is now calculated from Might increase.

### Shadow size ( eg. 30, 0 is none )       : 25
Render size of shadow sprite.

`graphics.shadowSize`

### Bump size ( eg. 30 )                : 35
Collision box size.

`physics.bumpSize`

### Bump height ( eg. 70 )              : 70
Collision box height.

`physics.bumpHeight`

### Bump dampen ( 0.0 to 1.0, lower is massive )    : 0.35
Reduces knockback from collisions.

`physics.bumpDampen`

### Weight ( 0 to 255 )             : 100
Weight of object. Used for collisions and knockback. Weight of 255 means infinite and is often used by Scenery objects. Can be used for inventory weight managment in the future.
`physics.weight`

### Jump power ( eg. 14.0 )             : 11.0
How high can it jump?

`attribute.jumpPower`

### Number of jumps ( eg. 1 )           : 1
Number of consecutive jumps it can do before it needs to touch the ground.

`attribute.numberOfJumps`

### Sneak speed ( 1 to 20, 1 is good )      : 1
At what speed the object will play the SNEAK animation. Unsure if still needed (can be made constant?).

`model.sneakSpeed`

### Walk speed ( 1 to 20, 3 is good )       : 3
At what speed the object will play the WALK animation. Unsure if still needed (can be made constant?).

`model.walkSpeed`

### Run speed ( 1 to 20, 5 is good )        : 5
At what speed the object will play the WALK animation. Unsure if still needed (can be made constant?).

`model.runSpeed`

### Fly to height ( 0 is none )         : 0
Will make the object levitate above the ground.

`attribute.flyToHeight`

### Flashing AND ( 1, 3, 7, 15...  255 is don't )   : 255
This will make the object model flash white every so often. How often is determined by the value as it is ANDed with the current game frame (i.e _currentFrame & graphics.flashingAND != 0).

`graphics.flashingAND`

### Transparency blending ( 255 is normal )     : 255
Makes this object's model transparent.

`graphics.alpha`

### Light blending ( 255 is normal )        : 255
Makes this object's model bright transparent.

`graphics.light`

### Transfer blending to weapons ( TRUE or FALSE )  : TRUE
**Deprecated. Can be removed.** I've changed every object in the game to transfer it's blending properties to whaterver objects it might be holding.

### Sheen ( 0 - 15, 0 is dull, 15 is shiny )    : 0
Adds a shining effect on top of the model.

`graphics.sheen`

### Phong mapping ( TRUE or FALSE )         : FALSE
Object will be rendered with phong mapping.

`graphics.phong`

### Texture X movement rate ( eg. 0.0 )     : 0.0
### Texture Y movement rate ( eg. 0.0 )     : 0.0
Makes the texture of the object move around on top of the model.

`graphics.textureMoveX`

`graphics.textureMoveY`

### Conform to hills like a chair ( TRUE or FALSE ) : FALSE
Will align the model flat on the mesh (like a tree) instead of straight up towards the sky (like a person).

`model.stickToMesh`

### Object is totally invincible ( TRUE or FALSE )  : FALSE
Makes the object invulnerable to all damage. Mostly used by scenery objects.

`attributes.invincible`

### NonIFrame Invulnerability facing ( 0 to 65535 ) : 0
Makes the object invulerable from attacks from specific direction when doing normal animations.

`model.nonIFrameInvulnerabilityFacing`

### NonIFrame Invulnerability angle ( 0 to 32768 )  : 0
Makes the object invulerable from attacks from specific direction when doing normal animations.

`model.nonIFrameInvulnerabilityAngle`

### IFrame Invulnerability facing ( 0 to 65535 )    : 0
Makes the object invulerable from attacks from specific direction when doing BLOCK or PARRY animations.

`model.IFrameInvulnerabilityFacing`

### IFrame Invulnerability angle ( 0 to 32768 ) : 10000
Makes the object invulerable from attacks from specific direction when doing BLOCK or PARRY animations.

`model.IFrameInvulnerabilityAngle`

### Defences
This section sorely needs updating. First of all we would like to support more than 4 types of armor or less than 4 if we wish to do so.

The old section looked like something like this:
```
Base defense rating of skin ( eg. 2 5 10 17 )   :  0  0  0  0
SLASH defense shift ( eg. 1 1 1 1 )     :  1  1  0  1
CRUSH defense shift ( eg. 1 1 1 1 )     :  1  1  0  1
POKE defense shift ( eg. 1 1 1 1 )      :  1  1  0  1
HOLY defense shift ( eg. 1 1 1 1 )      :  1  1  1  1
EVIL defense shift ( eg. 1 1 1 1 )      :  1  1  0  1
FIRE defense shift ( eg. 1 1 1 1 )      :  1  1  0  1
ICE defense shift ( eg. 1 1 1 1 )       :  1  1  0  1
ZAP defense shift ( eg. 1 1 1 1 )       :  1  1  0  1
SLASH inversion ( eg. F F F T )         :  F  F  F  F
CRUSH inversion ( eg. F F F T )         :  F  F  F  F
POKE inversion ( eg. F F F T )          :  F  F  F  F
HOLY inversion ( eg. T T T T )          :  T  T  T  T
EVIL inversion ( eg. F F F T )          :  F  F  F  F
FIRE inversion ( eg. F F F T )          :  F  F  F  F
ICE inversion ( eg. F F F T )           :  F  F  F  F
ZAP inversion ( eg. F F F T )           :  F  F  F  F
Acceleration rate ( eg. 40 38 30 20 )       : 60 60 60 60
```

We would need some kind of armor entry that contains the following info:

```
attributes.armor.0.name = Chainmail
attributes.armor.0.cost = 150
attributes.armor.0.defence = 50
attributes.armor.0.zapResist = 20
attributes.armor.0.zapModifier = INVERSE (or NORMAL or IMMUNE or CHARGE or MANACOST)
attributes.armor.0.acceleration = 50
```
attributes.armor.0 would mean tris0.png.
This could possibly be done better somehow, I'll leave that to you ;)

###Experience
```
Experience for level 1 ( 200 )          : 200
Experience for level 2 ( 400 )          : 400
Experience for level 3 ( 800 )          : 800
Experience for level 4 ( 1600 )         : 1600
Experience for level 5 ( 3200 )         : 3200
Starting experience ( eg. 0-500 )       : 0-0
Experience worth for this object ( 10 )     : 15
Experience exchange for this object ( 0.001 )   : 0.01
Experience rate... Finding secret ( 0.0 )   : 0.0
Experience rate... Winning quest ( 1.0 )    : 1.0
Experience rate... Using unknown ( 0.0 )    : 0.0
Experience rate... Killing enemy ( 0.9 )    : 0.9
Experience rate... Killing sleepy enemy ( 0.0 ) : 0.0
Experience rate... Killing hated enemy ( 2.0 )  : 2.0
Experience rate... Team kills enemy ( 0.1 ) : 0.1
Experience rate... Talking in character ( 1.0 ) : 1.0
```
I think we can remove the "Experience for Level" fields and make these same for all objects.
StartingExperience should be moved to SaveGame data as it is not really part of an object's Profile.

```
Experience exchange for this object ( 0.001 )   : 0.01
```
Can be removed as it is deprecated.

Should look something like this:
```
experience.value
experience.rate.findSecret
experience.rate.quest
experience.rate.bravery
experience.rate.combat
experience.rate.trickery
experience.rate.revenge
experience.rate.teamwork
expereince.rate.roleplay
```

### IDSZ
```
Parent ID ( eg. [FROG] for Trogs )      : [HUMA]
Type ID ( eg. [TROG] for Trogs )        : [BEAR]
Skill ID ( eg. [WMAG] for wizard spells )   : [NONE]
Special ID ( eg. [SUM0] for animated bones )    : [WAKE]
Hate group ID ( eg. [GOBL] for dwarves )    : [NONE]
Vuilnerability ID ( eg. [SILV] for werewolves ) : [NONE]
```

Pretty straight forward:
```
idsz.parent = [HUMA]
idsz.type = [BEAR]
idsz.special = [WAKE]
idsz.hate = [NONE]
idsz.vuilnerability = [NONE]
```
Note that the SKILL IDSZ is removed as it is **deprecated** and replaced by Perks.

### Object is an item ( TRUE or FALSE )     : FALSE
Can be grabbed by other objects? This is possible for pets.

`general.isItem`

### Object is a mount ( TRUE or FALSE )     : FALSE
Can be ridden by other objects?

`general.isMount`

### Object is stackable ( TRUE or FALSE )       : FALSE
Stacks in inventory when grabbed.

`ammo.stackable`

### Object's name is known ( TRUE or FALSE )    : FALSE
Name and ammo is known. We know if it is kursed and what it does.

`general.identified`

### Item of known usage ( TRUE or FALSE )       : TRUE
If we know how this item works, we might know other similar items?

`general.usageKnown`

### Item carries to next module ( TRUE or FALSE )   : FALSE
Object can be exported to a save game. Usually disabled for module specific items like quest items.

`general.exportValid`

### Item requires skill ID to use ( TRUE or FALSE ) : FALSE

`general.requiresSkill = [WMAG]`

### Object is a platform ( TRUE or FALSE)       : FALSE
Can other objects stand on top of this one?

`physics.isPlatform`

### Object collects money ( TRUE or FALSE )     : TRUE
Grabs money when walking over them?

`general.canCollectMoney`

### Object can open chests/doors ( TRUE or FALSE )  : TRUE
Can interact with chests and doors?

`ai.canOpenChestsAndDoors`

### DamageTarget type ( SLASH, CRUSH, POKE, HOLY, EVIL, FIRE, ICE, or ZAP )   : CRUSH
**Deprecated. Can be removed**

### Attack type if it's a weapon ( UNARMED, THRUST, SLICE, CHOP, BASH, LONGBOW, XBOW, FLINGED, PARRY, ZAP) : THRUST
What attack animation to play when used.

`model.attackAnimation`

### Particle attachments
```
Number of particles to attach ( 0 )     : 0
Reaffirm attachments when damaged ( NONE, SLASH,
  CRUSH, POKE, HOLY, EVIL, FIRE, ICE, ZAP,) : NONE
Particle type ( 0 to 3 )            : 0
```

Attaches particles to the model of this object. Torches or wands are a good example.
Reaffirm type means what kind of damage triggers attachment (like FIRE for litting a torch). Glowing eyes for monsters could also be particle effect.

```
particle.attachment.amount = 0
particle.attachment.reaffirmType = FIRE
particle.attachment.type = 2
```

### Left ( or only ) grip valid ( TRUE or FALSE )   : TRUE
Has a left hand it can grab stuff with.

`model.leftGripValid`

### Right grip valid ( TRUE or FALSE )      : TRUE
Has a right hand it can grab stuff with.

`model.rightGripValid`

### Particle attached to weapon ( TRUE or FALSE )   : TRUE
When activated are attack particles attached to the model of this object?

`particle.attack.isAttached`

### Particle type ( 0 to 3 )            : 0
When activated, which attack particle to spawn.

`particle.attack.type`

### Amount to spawn ( 0 to 10, 0 is NoPoof )    : 8
Poof effect is when object is removed from the game, it plays some particle effect like a dust cloud.

`particle.poof.amount`

### Facing add for each one ( 0 to 65535 )      : 8192
Adds direction offset to each poof particle spawned. (so that they spawn in every direction where object was before)

`particle.poof.facingAdd`

### Particle type ( 0 to 3 )            : 5
What kind of particle to spawn for poof effects.

`particle.poof.type`

### Blud valid ( TRUE or FALSE )            : TRUE
Spawn blood effects when object is hurt?

`particle.blood.valid`

### Particle type ( 0 to 3 )            : 1
What kind of blood effect to spawn.

`particle.blood.type`

### Character can walk on water ( TRUE or FALSE )   : FALSE
Character walks on top of water instead of sinking.

`attribute.canWalkOnWater`

### Character bounciness ( 0.00 to 0.95 )       : .60
Factor on how much objects bounce when they collide.

`physics.bounciness`

### Life healing when used ( 0.0 to 100.0 )     : 0.0
**Deprecated. Can be removed.**

### Mana cost to use ( 0.0 to 100.0 )       : 0.0
**Deprecated. Can be removed.**

### Life return rate, ( 0 to 255 )          : 0
Should be replaced by two fields similar to attributes.manaRegeneration:

`attribute.lifeRegeneration = 0.5-0.7`

`attribute.lifeRegenerationGainPerLevel=0.0-0.1`

### Stoppedby mask ( 48 is the only one )       : 48
Bitfield determining what kind of mesh flags this object collides with (wall, impassable, water, etc.). Afaik every object in the game uses 48, except the Ghost monster. I think this could be better replaced with a wall walking bool.

`physics.canWalkThroughWalls=false`

### More Skin data
```
Skin Name 0 ( use underscores for spaces )  : BAD
Skin Name 1 ( use underscores for spaces )  : BAD
Skin Name 2 ( use underscores for spaces )  : BAD
Skin Name 3 ( use underscores for spaces )  : BAD
Skin Cost 0 ( 0 to 65535 )          : 0
Skin Cost 1 ( 0 to 65535 )          : 20
Skin Cost 2 ( 0 to 65535 )          : 80
Skin Cost 3 ( 0 to 65535 )          : 200
```
**This is no longer needed. See Defences section.**

### Strength dampen for weapons ( 0.0 to 1.0 )  : 0.05
**Deprecated. Replaced by an IDSZ expansion.**

### Rider cannot attack ( TRUE or FALSE )       : FALSE
Determines if the rider of this mount can attack with its weapons.

`general.riderCannotAttack`

### Can be dazed ( TRUE or FALSE )          : TRUE
Immune to Daze effects?

`attributes.dazeImmune`

### Can be grogged ( TRUE or FALSE )        : TRUE
Immune to groggy effects? (another confusion effect)

`attributes.grogImmume`

### Permanent life add when used ( -256 to 256 )    : 0
**Deprecated. Can be removed.**

### Permanent mana add when used ( -256 to 256 )    : 0
**Deprecated. Can be removed.**

### Can see invisible ( TRUE or FALSE )     : FALSE

`attributes.canSeeInvisible`

### Chance of being cursed ( 0 to 100 )     : 0
Percent chance of being Kursed.

`attributes.kurseChance`

### Sound of Footfall ( -1 for none )       : -1
The sound it makes when it hits the ground.

`sound.footfall`

### Sound of Jump ( -1 for none )           : 0
The sound it makes when jumping

`sound.jump`

### IDSZ Expansions
As more attributes were added or changed, IDSZ expansions were added instead. These were optional. All profile data should probably optional where if a given field is not added to data.txt, the default value will be used instead. Order does not matter. I will list the profile expansions here:

**[STUK]**
Determines if particles are allowed to be attached to the model of this object.

`model.allowParticleAttachment`

**[PACK]**
Item is so big it cannot be put in your inventory.

`physics.isBigItem`

**[VAMP]**
Does the object has a reflection? (vampires don't)

`model.hasReflection`

**[DRAW]**
I do not know what this is for. Always draw even if not on screen? Debugging perhaps?

`graphics.alwaysDraw`

**[RANG]**
Is this a ranged weapon?

`general.isRangedWeapon`

We should also add one for melee:
`general.isMeleeWeapon`

**[HIDE]**
If the AI state is this number, the object is not rendered and cannot be interacted with.

`ai.hideState`

**[EQUI]**
Can it be equipped?

`general.isEquipment`

**[SQUA]**
Use a square collision box instead of a round or octogonal.

`physics.squareCollisionBox`

**[ICON]**
I do not know that this is for.

`graphics.alwaysDrawIcon`

**[SHAD]**
I do not know what this is for.

`graphics.forceShadow`

**[RIPP]**
Determines if this object causes ripples when moving in water.

`physics.causesRipples`

**[VALU]**
Is this object exceptionally valuable and always sold at full price, even if it was found in a shabby dungeon chest? e.g gems or gold bars.

`general.isValuable`

**[BOOK]**
Is it a spell book? If so, what kind of spell book (skin type)

`general.isSpellBook`

**[FAST]**
No action delay when attacking.

`general.fastAttack`

**[STRD]**
**[INTD]**
**[DEXD]**
Might/Intellect/Agility increases damage of this weapon.

`particle.damageBonusMight`

`particle.damageBonusIntellect`

`particle.damageBonusAgility`

**[MODL]**
Actually many different attributes of the model:
`physics.bumpOverrideSize`

`physics.bumpOverrideSizeBig`

`physics.bumpOverrideHeight`

`graphics.dontCullBackFaces`

`graphics.skinHasTransparency`

**[POOL]**
Can learn this perk. This can be listed multiple times.
```
perks.canLearnPerk = Speed
perks.canLearnPerk = Brutal_Strike
perks.canLearnPerk = Dodge
```


There are more attributes that are stored for SaveGames. I will write these on a seperate page.