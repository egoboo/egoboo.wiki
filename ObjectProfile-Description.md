Each object in the game has a data.txt file that describes the ObjectProfile of a given game object. This page will document the meaning of each field and a suggested new name for it. The idea is to convert all old data files into the following new pattern:
```
ValueName = value
``` 


***


### Object slot number ( 0 to 63, don't use twice ) : -1
Slot numbers are **deprecated**. These are normally calculated dynamically now. But we still need them for some old AI scripts that depend specific Profiles to have a given ID.

`general.overrideProfileID`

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

`general.lifeColour`

### Mana point bar color ( 0 to 5, 5 is purple )    : 5
Which row in basicdat/bars.png to use for manabars. We could change this to become a more sensible value like RED, PURPLE or WHITE.

`general.manaColour`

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


// More physical attributes
Size ( eg. 1.0 )                : 1.0
Size increase per level ( eg. 0.05 )        : 0.02
Shadow size ( eg. 30, 0 is none )       : 25
Bump size ( eg. 30 )                : 35
Bump height ( eg. 70 )              : 70
Bump dampen ( 0.0 to 1.0, lower is massive )    : 0.35
Weight ( 0 to 255 )             : 100
Jump power ( eg. 14.0 )             : 11.0
Number of jumps ( eg. 1 )           : 1
Sneak speed ( 1 to 20, 1 is good )      : 1
Walk speed ( 1 to 20, 3 is good )       : 3
Run speed ( 1 to 20, 5 is good )        : 5
Fly to height ( 0 is none )         : 0
Flashing AND ( 1, 3, 7, 15...  255 is don't )   : 255
Transparency blending ( 255 is normal )     : 255
Light blending ( 255 is normal )        : 255
Transfer blending to weapons ( TRUE or FALSE )  : TRUE
Sheen ( 0 - 15, 0 is dull, 15 is shiny )    : 0
Phong mapping ( TRUE or FALSE )         : FALSE
Texture X movement rate ( eg. 0.0 )     : 0.0
Texture Y movement rate ( eg. 0.0 )     : 0.0
Conform to hills like a chair ( TRUE or FALSE ) : FALSE


// Invulnerability data
Object is totally invincible ( TRUE or FALSE )  : FALSE
NonIFrame Invulnerability facing ( 0 to 65535 ) : 0
NonIFrame Invulnerability angle ( 0 to 32768 )  : 0
IFrame Invulnerability facing ( 0 to 65535 )    : 0
IFrame Invulnerability angle ( 0 to 32768 ) : 10000


// Skin defenses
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


// Experience and level data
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


// IDSZ Identification tags ( [NONE] is valid )
Parent ID ( eg. [FROG] for Trogs )      : [HUMA]
Type ID ( eg. [TROG] for Trogs )        : [BEAR]
Skill ID ( eg. [WMAG] for wizard spells )   : [NONE]
Special ID ( eg. [SUM0] for animated bones )    : [WAKE]
Hate group ID ( eg. [GOBL] for dwarves )    : [NONE]
Vuilnerability ID ( eg. [SILV] for werewolves ) : [NONE]


// Item and damage flags
Object is an item ( TRUE or FALSE )     : FALSE
Object is a mount ( TRUE or FALSE )     : FALSE
Object is stackable ( TRUE or FALSE )       : FALSE
Object's name is known ( TRUE or FALSE )    : FALSE
Item of known usage ( TRUE or FALSE )       : TRUE
Item carries to next module ( TRUE or FALSE )   : FALSE
Item requires skill ID to use ( TRUE or FALSE ) : FALSE
Object is a platform ( TRUE or FALSE)       : FALSE
Object collects money ( TRUE or FALSE )     : TRUE
Object can open chests/doors ( TRUE or FALSE )  : TRUE


// Other item and damage stuff
DamageTarget type ( SLASH, CRUSH, POKE, HOLY,
                    EVIL, FIRE, ICE, or ZAP )   : CRUSH
Attack type if it's a weapon ( UNARMED, THRUST,
                     SLICE, CHOP, BASH, LONGBOW,
                     XBOW, FLINGED, PARRY, ZAP) : THRUST


// Particle attachments
Number of particles to attach ( 0 )     : 0
Reaffirm attachments when damaged ( NONE, SLASH,
  CRUSH, POKE, HOLY, EVIL, FIRE, ICE, ZAP,) : NONE
Particle type ( 0 to 3 )            : 0


// Character hands
Left ( or only ) grip valid ( TRUE or FALSE )   : TRUE
Right grip valid ( TRUE or FALSE )      : TRUE


// Particle spawning on attack order ( for weapon characters )
Particle attached to weapon ( TRUE or FALSE )   : TRUE
Particle type ( 0 to 3 )            : 0


// Particle spawning for GoPoof
Amount to spawn ( 0 to 10, 0 is NoPoof )    : 8
Facing add for each one ( 0 to 65535 )      : 8192
Particle type ( 0 to 3 )            : 5


// Particle spawning for Blud ( If you want it, you put it in... )
Blud valid ( TRUE or FALSE )            : TRUE
Particle type ( 0 to 3 )            : 1


// Extra stuff I forgot 
Character can walk on water ( TRUE or FALSE )   : FALSE
Character bounciness ( 0.00 to 0.95 )       : .60


// More stuff I forgot
Life healing when used ( 0.0 to 100.0 )     : 0.0
Mana cost to use ( 0.0 to 100.0 )       : 0.0
Life return rate, ( 0 to 255 )          : 0
Stoppedby mask ( 48 is the only one )       : 48
Skin Name 0 ( use underscores for spaces )  : BAD
Skin Name 1 ( use underscores for spaces )  : BAD
Skin Name 2 ( use underscores for spaces )  : BAD
Skin Name 3 ( use underscores for spaces )  : BAD
Skin Cost 0 ( 0 to 65535 )          : 0
Skin Cost 1 ( 0 to 65535 )          : 20
Skin Cost 2 ( 0 to 65535 )          : 80
Skin Cost 3 ( 0 to 65535 )          : 200
Strength dampen for weapons ( 0.0 to 1.0 )  : 0.05


// Another memory lapse
Rider cannot attack ( TRUE or FALSE )       : FALSE
Can be dazed ( TRUE or FALSE )          : TRUE
Can be grogged ( TRUE or FALSE )        : TRUE
Permanent life add when used ( -256 to 256 )    : 0
Permanent mana add when used ( -256 to 256 )    : 0
Can see invisible ( TRUE or FALSE )     : FALSE
Chance of being cursed ( 0 to 100 )     : 0
Sound of Footfall ( -1 for none )       : -1
Sound of Jump ( -1 for none )           : 0