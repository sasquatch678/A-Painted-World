# <p align="center">2.5.1 / Revision 15</p>

***

## UPDATED
- Economy Framework - Enhanced Economy Citizen Empire Bank Inventory Gold
- EditorIDMapper
- Simple Inheritance
- OOO Enhanced - missing resources

***

## BUG FIXES
- when playing with Better Vanilla Leveling, major skills will no longer count as two skill increases towards attribute bonuses. This is to prevent a bug where custom skills selected as a major skill would not contribute to your levelups
- fixed an issue when using OblivionXP that prevented it from working
- fixed landscape issues at the new priory outside the IC
- fixed missing/broken LODs

# <p align="center">2.5 / Revision 14</p>

***

## ADDED
- JALOD - Cyrodiil
- JALOD - Shivering Isles
- slowLandscapeLODGen - Terrain LOD Generator
- LOD Seams Be Gone
- Photo Mode
- Reduced Power Attack Endlag
- Fix Fingerbowl Cave Trap
- Harvest Flora xOBSE
- No Dog or Wolf Yelps
- Loot Menu - NPC Targeting Optimization
- Finesse
- Everything Glows (and Walkable Oblivion Gates)
- High Acrobatics Shaking Fix - Air Steering Cap
- Inactive Window Scroll Fix
- Custom Skill Section in MO2 - Enchanting, Unarmored, Spears, Pickpocket, and Separate Short/Long Blade and Axe Skills (all optional)
- Baka Remastered Leveling - replacing Remastered Attributes
- Oblivion Symphonic Variations Music Suite (optional)
- ForgetSpell (OBSE)
- Alex's Simple Mark and Recall Spells
- Druid Mod Remade
- Region Revive - Lake Rumare
- Economy Framework
- Enhanced Economy - Lubrons patch - edited by Dispensation - very barebones config, purely to decrease enchanted item value

***

## UPDATED
- Mannimarco Revisited - Patched and Bug Fixed
- EditorIDMapper
- OCRAFT - Cobl Glue
- OCRAFT - Stations for Sale
- AddActorValues Fix
- Crash Logger Improved
- OCRAFT - Oblivion Crafting Framework
- Reaction Voices (ElevenLabs)
- OOO Enhanced
- Citizen Empire Bank
- Better Cities
- Nirnroot Quest Revised

***

## REMOVED
- Landscape LOD generator 5_15c - redundant
- Evenstars Colourwheel LOD Update - redundant
- ULP (Ultimative LOD Pack) - redundant
- Optimized VWD - redundant
- J3 Atlassed VWD 2 - redundant
- J3 Atlassed VWD 2 - Shivering Isles - redundant
- Food and Drink Quotes
- ILOO Interior Lighting Oblivion Overhaul - causes rain in interiors and other strange weather/visual bugs
- Remastered Attributes - replaced with Baka Remastered Leveling
- Leveling through training only
- Supreme Magicka - major contributor to script lag, while many features it adds are already available through av latta magicka
- Magicka Based Enchanting Limits - redundant

***

## CHANGES
- reorganized optionals section of MO2
- controller profile now uses 360 movement from NorthernUI - disabled WalkBlessed on this profile
- added a performance graphics option
- better vanilla leveling is now the default leveling option
- can now fast travel to and from the Imperial City without the black box or double load screen
- reworks to every birthsign, for better balance and more interesting/useable/balanced effects
- leveling up now requires sleep like in vanilla, applies to all leveling options
- strength encumbrance multiplier reduced to 6 (was 8)
- disabled merchant gold settings in MOO - buggy and redundant with enhanced economy
- greatly reduced the gold cost of enchanting and spellmaking, so that these systems are more accessible earlier on in the game - magicka and access to higher level souls/soulgems should be the limiting factor
- many abilities from Physical Techniques have been reworked for better balance within the modlist and to use effects from Av Latta Magicka where possible
- sprinting is no longer cancelled while in the air, but no longer uses a unique animation in third person, as this could cause several bugs and allowed several exploits related to the model update
- major skills no longer grant bonus health, magicka, or fatigue (to support the addition of custom skills which can't receive these bonuses)
- attributes now have the same secondary effects as the remaster - strength has a minor effect on your health, agility has a minor effect on your fatigue, endurance has a minor effect on your health regeneration rate
- the cheat death available to Orcs on a 5 minute cooldown has been replaced with a new passive ability - Bloodthirst: Restore 15 points of health when you kill an enemy.
- sprint is no longer tied to the grab keybind, it is hardcoded to shift, or LB on controller
- multiple changes to various combat scripts and variables to make melee combat less clunky/awkward, especially early on when attributes are low
- joining the mages guild will no longer spam you with quest updates
- LINK has been temporarily disabled, as it will cause crashes when leaving bank menus. I'll release a hotfix once this is resolved.


## BUG FIXES
- opening a bank account and speaking with a merchant will no longer prevent clicking on other mod added menus.
- fixed an issue where the Chameleon effect from the Shadow birthsign wasn't activating on sneak attempts after the first
- rested xp no longer applies when oblivionxp is disabled, to prevent a bug where skill values could raise exponentially quickly
- fixed an issue in "Pitched Battle" where the quest would not proceed - my bug
- fixed an issue in "Fiery Devotion" where the quest could not be completed without console commands - mod bug
- fixed an issue where the Count would not have the needed dialogue topics to start "Mazoga the Orc" - not sure what the actual trigger is supposed to be, but now the dialogue topic just gets added on game start
- fixed multiple issues in the ayleid ruins of Anutwyll, Nonungalo, and Lipsand Tarn
- fixed landscape issue between anvil and kvatch where the order of the hour hq used to be
- fixed skin seams with golden saint and dark seducer armor
- removed duplicate copy of the cathedral of julianos and cathedral of stendarr that could be seen from the city exterior


# <p align="center">2.4.3 / Revision 13</p>

***

## ADDED
- Pick Me - lockpicking interface retexture
- No Lockpick Activate
- s6o6t LORE - Oblivion Gates Replacer - fixed conflict with AWLS
- Statues of Cyrodiil for Oblivion Classic

***

## UPDATED
- OCRAFT - Stations for Sale
- Crash Logger Improved - crash logs finally work on the controller profile!

***

## REMOVED
- Modern Security Overhaul
- Pay fine no process - incompatible with Join the Imperial Legion

***

## CHANGES
- to better benefit spellswords and the physical techniques all combat skills have access to, the counter attack mechanic now grants 10% spellpower for 3 seconds in addition to the attack damage buff. The staff version now grants 15% spell power for 5 seconds (was 10%)
- the Skeleton Key now fortifies 10 points of Luck (was 40 Security)
- reduced xp awarded in OblivionXP from lockpicking
- nirnroot quest no longer gives an annoying quest popup the first time you loot one, now just adds a topic you can choose to follow up on to begin the quest instead
- tentatively enabled autosaves on wait/rest - so that respawn points will always be synced to a recent save location, and you no longer have to remember to do both or treat them as their own separate mechanic (still best practice to make occasional hard saves)

***

## BUG FIXES
- removed the particles from the Ayleid Statues of Magical Fortitude in Frostcrag Spire as the particles would cause fps to plummet
- fixed a floating magic pillar in anutwyll
- mowed the remaining grass growing through the cobblestone in the arena district
- fixed clipping landscape in the palace district
- fixed a crash which could occur after selling a mortar and pestle to Angalmo in the Chorrol Mages Guild and saving the game
- removed bwfern01.nif from the 2020 Retexture Project mod as this could cause a crash when loading an exterior cell
- finished fully integrating and patching the Join the Imperial Legion questline
- fixed bug which could cause player controls to remain disabled after respawning with the alternate death mod which would soft-lock the game and force the player to restart
- corrected description of the Altmer spell sensitivity passive to correctly reflect that it is a 15% bonus - not 35%


# <p align="center">2.4.2 / Revision 11</p>

***

## ADDED
- No Menu Pause - configured to only unpause during book menus to avoid bugs when other menus are unpaused, but you can at least use this to read books to pass time naturally instead of just waiting
- Knights of the Nine Revelation - OOO Adaptation
- ILOO - Interior Lighting Oblivion Overhaul
- Mannimarco Revisited - Patched and Bug Fixed
- Elsweyr Mysteries Voices (ElevenLabs)
- No Daedric Quest Level Locks
- No Hermaeus Mora Daedric Quest Requirement

***

## UPDATED
- Base Object Swapper

***

## REMOVED
- Redguardians
- Arena Poster

***

## CHANGES
- enabled ORC shadows again, reworked to be easier on performance
- disabled ORC terrain and DOF shader
- enabled a few new hairstyles for human/elf races
- increased sleep/wait time to 500ms (was 150) to allow time for scripts to catch up/run properly when sleeping/waiting. this is still 50% faster than vanilla.
- replaced most grasses with those from the 2020 Retexture Project mod
- reduced frequency of the tall weed groundcover grass
- disposition increases no longer reward xp in oblivionXP
- increased the level cap in oblivionXP to 100
- reduced the fatigue drain of holding a drawn bow by 50% at all skill levels
- running out of fatigue while holding a drawn bow no longer knocks you down
- reduced the fatigue regen penalty of your equipped armor weight by 20%
- executing a timed block will now give you 5 points of fortify attack for 3 seconds. if you have a staff equipped, a timed block will give 10% spellpower for 5 seconds instead
- reduced the volume of the timed block sound effect
- increased min jump height
- reduced the amount of valuable ingredients which could be found as random dungeon loot
- reduced the spawn chance of harpies
- vanilla creatures now have more variety - some use the s6o6t model replacer and some use their vanilla model
- cleaned up the premade class screen by disabling classes which were already extremely similar to another premade class
- minor improvements to the world map texture
- Death and his horse Binkie have been removed from the game
- the White Rabbit and Red Queen have been removed from the game

***

## BUG FIXES
- fixed the bug which caused severe performance degradation when approaching certain cities, but was immediately fixed aftering entering an interior and leaving
- fixed a bug with actor shadows where both the shadows from ORC and the vanilla shadows would render after transitioning from an interior cell->small worldspace->large worldspace
- fixed lighting issues in the temple of the one during the main quest
- fixed bug preventing horses and other creatures from regenerating fatigue
- removed mismatched argonian head normals from Seamless
- removed minimum fatigue requirements to attack which also fixes a bug that could sometimes prevent using left click in menus
- removed female clothing meshes from Vanilla Gear Redux due to buggy and unwanted physics
- the athletics buff gained by sprinting will no longer trigger the Athletics lesser power Second Wind to be upgraded
- fixed three morningstar mace meshes from OOO Enhanced to be properly tagged as 1handed weapons so that they will actually be wielded/appear equipped by the wielder
- removed the duplicate version of Fieldhouse Cave created by OOO Enhanced, for better compatibility with modded quests
- updated folder structure of all base object swapper mods which have been broken and non-functional since Base Object Swapper was updated in 2.1.11 of February of this year

***

# <p align="center">2.4.1 / Revision 8</p>

***

## ADDED
- Oblivion Movement Overhaul
- The Ayleid Steps - OOO Adaptation

***

## CHANGES
- replaced some rock and landscape textures
- removed mythic dawn armor and hood models from vanilla gear redux

***

## BUG FIXES
- fixed a severe bug with rested xp when oblivion XP is disabled which could cause a stack overflow with skill levels
- fixed font section of the oblivion.ini on the normal profile
- can now disable all mods under the voice addons separator without causing the load order to shift
- can no longer drop av latta magicka's bound items so they can't become permanent
- vanilla bound weapons now use the same enchantment that av latta magicka adds to its bound weapons (soul trap + banish)

***

# <p align="center">2.4.0 / Revision 7</p>

***

## ADDED
- Mage Equipment Improved Staff Meshes
- Boxow Simple Dodge Fix
- Boxow Simple Arrow Denock
- Physical Techniques
- UL Dark Forest Lighter
- Vanilla Gear Redux - Reasonable Flavor
- Reverb Support EAXtensions
- Reverb Support for Oblivion
- DSOAL - True 3D Sound for Headphones (HRTF mod)
- Class Warfare
- Character Specific Saves
- Boxow Always Run By Default
- Improved Moons
- Better Vanilla Leveling - optional
- Extended UI Descriptions Addon
- Unique Chapels
- Unique Chapels Revisited
- Unique Chapels Improved Meshes
- OCRAFT Cooking Recipes For Cobl
- Join the Imperial Legion
- Soulgem Magic
- Pay fine without processing
- Grimbots DLC Book Jackets
- Book Jackets Oblivion High Res BAIN
- Reflect damage reflect spells and spell absorbtion no mitigation
- Weapon Enchantment Tweaks - Recharge Over Time and Balanced Azura's Star
- Mages Guild Skip Recommendations
- MOO Bandages Unusable In-combat
- Frostcrag Reborn - OOO Adaptation
- Hoarfrost Castle - OOO Adaptation
- Citizen Empire Bank
- Skyrim Style Food
- Runestones for Later - Bankable Bound Items

***

## UPDATED
- OOO
- OOO Enhanced
- Av Latta Magicka
- Maskar's Oblivion Overhaul
- MOO Non ES Franchise Recolors
- Artifacts Reshoveled
- The Ayleid Steps
- Thievery in the Imperial City - Tweaks and Fixes
- Artifacts Redone
- Unique Artifacts for Unique People
- Ducks and Swans-Scripts Patched-UL Compatible
- Vampires Reshoveled
- Simple Inheritance
- Star's Extended Dialogue
- Living Oblivion
- Better Cities - OOO Adaptation

***

## REMOVED
- Oblivifall - Losing My Religion
- OCOv2 Orsimer Overhaul
- Lore Dialogue 300 Updated
- Skill Specialization
- Vilja
- Better Cities Lite
- Put it in its Place - Enhanced Grabbing
- Simple Primary Needs - redundant with changes to health regen and food system detailed below
- Status Bars for Needs
- New Eye and Crosshair for UI
- Skooma Refining & Addiction Enhanced 
- CPU Affinity - redundant
- Better recoil and stagger - this is what made melee combat feel so weightless and floaty
- Ayleid Wells Revamped - More Useful Ayleid Well Mod
- MOO - katkat's TW 3 Wolves Patch
- Katkat TW3 Bears
- Dynamic Map - the lag when opening the map menu is too annoying
- Properly equipped vampires
- Boon Stones

***

## CHANGES

Performance
- reworked shadow settings to be much more performance friendly and improve AMD compatibility
- disabled ORC skin shader for improved AMD compatibility
- greatly improved rainy weather performance
- optimized lods for improved performance
- downscaled many textures - down to 109gb total list size

User Interface
- removed UI sounds from Performance Sound mod, no more static in menus
- HUD bars now stack on the left instead of centered
- replaced Darn fonts with the larger style so they are a bit easier to read

General Gameplay
- there is now a small innate health regen while out of combat
- each starting attribute for all races is now 5 points higher
- disabled speech mechanics from Supreme Overhaul - I think these are confusing for most people (including me) and not interesting anyway
- increased bribe costs substantially
- OblivionXP now rewards 45 skill points on level up (was 40)
- rested XP now applies to skill leveling rate for other leveling options, not just experience gained in Oblivion XP
- enabled small xp rewards from the following actions that previously did not award xp - picking locks, raising disposition with npcs, pickpocketing npcs, brewing potions, and stealing
- increased the amount of xp rewarded for each location discovered and each point of fame/infamy gained
- increased xp rewarded from kills, and added the ability for it to scale with player level
- slightly reduced base quest xp rewarded but added the ability for quest experience to scale with the player's level
- removed the non-unique items added by Nosferat's loot mod so vendor inventories should be much less cluttered
- the magnitude of player created potions is now more dependent on the player's alchemy skill, rather than their alchemy equipment
- there are many new recipes for food, split between the oven and cooking pot
- uncooked foods now restore a small amount of health instead of restoring fatigue, like in Skyrim
- simpler cooking recipes restore more health, in addition to their other alchemical effects
- the highest tier of cooked food requires many ingredients, and fortifies two attributes by 10 points for 10 minutes. There are four types in this tier - cooked meat, cooked seafood, cooked vegetables, and baked. Each fortifies a unique set of attributes.
- "Beggar's Blessing" now fortifies personality and speechcraft by 20 (was just mercantile by 10) - I wanted to make the bonus more worthwhile and give characters less skilled in speech and illusion magic a decent and accessible way to help obtain information. higher speechcraft also just raises your max disposition cap, so you still have to actually put in work in the minigame.
- merchants will now only completely refuse service if disposition is below 15 (was 30) - they have to reaaally not like you now to not even want to make money off of you
- the quest "An Unexpected Voyage" is now available from level 1 (was 3)
- attribute descriptions now include the skills they govern, for when Oblivion XP is disabled
- increased base skill leveling rates, for when Oblivion XP is disabled
- improved the appearance of sewer water

Races
- Breton passive magic resistance reduced to 15%
- Altmer spell sensitivity reduced to 15% (was 35%) - the fact that this also affects enchantments is incredibly potent, and while I don't want to remove that feature the previous value was too high.

Birthsigns
- Shadow passive no longer restores health, now grants 25% chameleon while crouched (in addition to the movement speed)
- Tower passive increased to 20% reflect damage (was 10%) since reflect damage no longer also reduces damage taken
- Steed lesser power now fortifies speed and athletics by 100 points (was 200)
- Lord lesser power reduced to 50% weakness to magic and weapons (was 100%). Health regen reduced to 3/s (was 8/s), and now also restores the same amount of fatigue. Duration increased to 30s (was 15s)
- Warrior lesser power now grants 15 points of Shield for the duration instead of restoring fatigue, mostly to avoid overlap with the new Lord power.

Magic
- staves crafted through Infinitum Compendium no longer have infinite charges (really op with paralysis staff)
- increased base magicka regen by 50%
- increased the base cost of fire, frost, shock, and poison damage so it is more difficult/requires more magicka to create giga one-tap spells
- reduced the effect of willpower on magicka regen as especially when going past 100 willpower, it was incredibly fast
- Personality now influences the max effectiveness of illusion spells
- Charm spells can no longer be resisted
- can add one enchantment per 100 magicka (was 150)
- increased the base cost of Fortify Attack, Fortify Elemental Weapons, and Concentration: Restore Health by 50%
- reverted bound weapons to their vanilla appearance
- reflect damage and reflect spell now have a cap of 100% (was 85%) since they no longer also prevent damage (affects enemies and player)
- ayleid wells no longer give a permanent fortify magicka buff. instead they restore magicka 2 points and increase the rate at which your enchanted weapons recharge for 5 minutes
- low and medium level staves no longer have an intelligence requirement to use

Combat
- the dodge unlocked from acrobatics at 50 skill can now be used with one button press (alt on keyboard, X/Square on controller)
- reduced the amount of fatigue spent by jumping by 30%
- recoil and stagger actually work consistently now, previously they were so short it made combat feel very floaty and like hits had no impact
- increased the power attack delay to avoid accidentally triggering power attacks
- bashing now costs 30% of your max fatigue, not a flat cost of 75 fatigue points
- timed blocks now play a unique sound when triggered to better differentiate from regular blocks
- improved attack speed formula so that certain enemies are less comically slow while still being reactable

...and many more small changes here and there!

***

## BUG FIXES
- fixed savage trolls being invisible
- fixed parallax warping on exterior fort meshes
- reverted argonian head mesh to base OCOv2/Seamless to avoid clipping with hoods
- alt death mod will no longer knockback the player after respawn which in some cases could delay/prevent controls being re-enabled
- fixed issues with the Mages Staff quest not progressing
- Highwaymen will no longer run up to you just to tell you not to speak with them, they'll just try to rob you like normal
- fixed clipping in a few of the mages guilds with infinitum compendium content
- fixed bug which could cause vampires to permanently affect max health if the player respawned while under the effects of their drain spell
- removed a bunch of spectators in the arena to improve performance
- deleted Better Cities dll file - supposedly this is outdated and no longer needed, can sometimes cause crashes on save/load transitions
- removed summon spells from OOO's Bosmer and Sylvan NPCs around the Gold Coast - hopefully this will resolve crashes in the area
- clams will no longer have multiple pearls
- fixed issues related to fortifying attributes and losing permanent health/fatigue/mag when the effects expired
- fixed a bug in which gambling dialogue could get stuck, resulting in an infinite loop with the player being unable to leave the dialogue

***


## **2.3.7**

**Added**
- One-Handed Overhand Strike
- Better Cities Lite
- AddActorValues Fix

**Updated**
- De Rerum Dirennis - Alchemy Overhaul
- Infinitum Compendium
- Infinitum Voiced Addons
- Races Reshoveled
- Extended UI

**Removed**
- Switchable Lightsources - suspected to cause ctds
- Custom Animation Framework - suspected to be causing ctds
- True Spears - no need for it with dependencies removed

**Changes**
- alternate death mod no longer teleports you to a death cell or gives you a penalty. You just respawn where you last slept or rested. That's it.
- slightly increased base run speed

**Bugfixes**
- fixed a bug causing Altmer spell sensitivity (both the positive and negative part of it) to be 50% rather than 35%
- fixed a bug that caused the master light armor perk to not actually do anything
- reworked the metamagic empower ability so that it will no longer crash the game. when toggled on, it now fortifies spellpower by 50% but damages 10 points of magicka/s

## **2.3.6**

**Added**
- EditorIDMapper
- Custom Animation Framework
- True Spears
- Oblivion Performance Runtime
- Oblivion Magic Extender Fix

**Removed**
- RuntimeEditorIDs

**Changes**
- elemental shield effects no longer deal aoe damage around you. Instead they only apply the damage when struck while these effects are active (requires new game to take effect, or increase the elemental shield multiplier in the ingame mods menu for Av Latta Magicka to 0.1)

**Bugfixes**
- fixed a package on Shuravi (the innkeeper of the Three Sisters Lodge) that could not be completed, causing her to spazz out constantly and not provide services
- removed several light sources in the chapel of dibella to greatly improve fps in the cell

## **2.3.5**

**Added**
- Classic Sword Replacers - Retextured
- Modern Engine Fixes
- Shroud Over Stalrous Manor Voices (ElevenLabs)

**Updated**
- Unofficial Oblivion Patch - UOP
- Unofficial Oblivion DLC Patches - UODP
- Unofficial Shivering Isles Patch - USIP
- Knights of the Nine Revelation - Unvoiced Voices (ElevenLabs)
- Kragenir's Death Quest Voices (ElevenLabs)
- Order of the Dragon EV Voices (ElevenLabs)
- Tales of Cyrodiil Voices (ElevenLabs)
- Maskar's Oblivion Overhaul

**Changes**
- improved unique visual appearance of Peryite's Realm
- changed color palette of Boethiah's Realm to be more unique
- changed overall merchant gold multiplier to 2x (was 1.5x) and changed merchant gold cap to 40,000 (was 20,000)

**Bugfixes**
- fixed bug causing tamed creature slots to not match the perk description

## **2.3.4**

**Updated**
- Simple Inheritance
- OOO Enhanced
- OOO - Oscuro's Oblivion Overhaul - Updated
- Join the Mythic Dawn
- Modern Security Overhaul

**Removed**
- Brutish Male Orcs for OCOv2 - clipping with beards/floating hair

**Changes**
- major texture reshuffle and decisions on what overwrites what - end result is many detailed and bumpy textures instead of smooth and flat - in some cases the texture only fidelity might be a bit worse than before, but I think in context of the total visual package (colors, texture, shaders) really makes a huge immersion difference
- there's also been a pretty major shader overhaul to enhance the effects of the texture changes above
- Argonians now use a more detailed head mesh - in the process they have lost the ability to use different colors for spines/horns (can still use color on feathered hairstyles)
- removed the fork quest at Sheogorath's Shrine for the Spear of Bitter Mercy - the quest itself is not good, the spear is actually a reskinned staff and as such does no damage on its own, all of it is heavily scripted and a mess and just not implemented well. also randomly uses player.modav to give you 1000 health and magicka for some reason??
- removed model replacer for trolls - looks out of place, doesn't feel "Oblivion"
- reworked Sidri-Ashak Runestone since the refraction shader is enabled for Chameleon now, and being permanently invisible is kind of annoying. The stone now grants 25 points of Speed while in the shadows (was 25 Chameleon).
- Mazken no longer have passive chameleon for the same reason as the change to the Sidri Ashak runestone

**Bugfixes**
- finally figured out a way to fix the alt khajiit female body texture quality, looks much better now
- replaced/removed some op loot in the Caldera Mage's Guild
- fixed Saint Jiub's statue in Caldera using the wrong skin texture
- removed a copy of Azura's Star from Yana's House in Bravil as it could be pulled through the bars with telekinesis
- fixed a crash that could occur whenever a cell with a specific Steel Staff from OOO Enhanced was loaded
- fixed a crash that could occur when selling a mortar and pestle to Felen Relas in the Anvil Mages Guild
- fixed a random underwater treasure chest that was missing a model
- fixed a gold brick that was inaccessible and is needed for the Counterfeit Gold quest from Tales of Cyrodiil
- fixed issue preventing some voices from Kotn Revelations from working

## **2.3.3**

**Added**
- OCOv2 Orsimer overhaul
- Brutish Male Orcs
- Groundcover for no grass textures
- Living Oblivion
- John Cyrodiil's beef soup (upscale dump)

**Removed**
- Oblivion Grass Overhaul
- Oblivion Upscaled Textures BSA
- Oblivion AI Textures (OAT)
- Bomret's Texture Pack for Shivering Isles BSA

**Updated**
- Better Cities
- OOO Enhanced

**Changes**
- alternate death mod will now respawn you at the place you last rested (ie. slept or used the wait menu) instead of a random shrine. There is a fallback location at the Temple of the One in the Imperial City, in case the player has yet to rest.
- no longer using progressive formula for magicka pools as it's way too restrictive early on, instead intelligence just gives 2 points of magicka again
- changes to how magicka costs scale with skill level with the intent to flatten costs - early game should stay relatively unchanged/cheaper, while late game costs will be higher as the cost reduction doesn't scale as hard as before
- increased base magicka regen to 0.25 (was 0.15)
- reduced the fortify attack bonus on the Warrior's Rage lesser power to +5 (was +10)
- small overhaul of blackwood region, removed all coconut palms and replaced cypress "cluster" models with a more leafy tropical one
- argonians now use the base OCO texture instead of the one from seamless - there is a very tiny  neck seam, but it's hard to notice and the face itself looks so much better I don't care
- enabled ORC's underwater shader to eliminate the transparent "seam" as you submerge
- replaced some grass textures/models

**Bugfixes**
- fixed refraction shader not working
- fixed broken landscape on beach of the gold coast

## **2.3.2**

**Added**
- Spirit Stones
- Fewer Random Oblivion gates

**Changes**
- restored flicker and pulse lighting to many light sources - doesn't have much of a performance impact as previously thought
- re-enabled keyboard navigation in the inventory menu for the normal profile
- reduced base run speed a bit, and reduced sprint fatigue drain to -1/s (was -3/s)
- reduced min jump height - requiring more of an investment in acrobatics (or fortifying it) to jump great distances
- reduced baseline attack speeds - keep in mind this also affects enemies, giving you more reaction time to counter attacks by dodging, blocking, or bashing. However the player can improve this overtime throughout a playthrough, while enemies attack speed stays relatively static.
- fatigue now only starts to have an effect on the attack speed formula when below 50% fatigue (was 85%)
- increased the combat hit cone to 40 degrees (was 35) so that attacks that look like they should have landed will actually land more often
- slightly increased base magicka regen and the multiplier it receives from willpower
- reduced the chance of random enemy encounters on roads by 10%
- summon skeleton archer is no longer considered a starting spell, as the magicka cost is far greater than you can possibly obtain at an early level - you already have summon imp as an early game summon
- reduced penance attribute and skill drains to -5 (was -10). Penance of Arkay now drains Health 15 points and fatigue 25 points (was 25 and 50). Zenithar no longer drains all skills by a lesser amount, just Luck by 8.
- reduced penance durations to 1200s (was 12000)
- increased fDamageSkillBase and fDamageStrengthBase to 0.6 (was 0.4) - I think currently weapons can do good damage *IF* you fully invest into them with the combat specialization and a combat oriented birthsign. For hybrid builds your weapon can feel like a bit of a noodle early on if you didn't go for a class with combat specialization, so increasing the base amount your attribute/skill contributes should help this scenario without overbuffing the scaling of pure combat builds.

**Bugfixes**
- fixed an issue that prevented toggling some light sources that should have been - much more should be toggleable now
- fixed a bunch of mounted goblin heads clipping into the wall of the skingrad fighters guild
- fixed issue that caused actor shadows to not be rendered in interiors
- fixed an issue that caused exterior actor shadows to not render the actors head
- replaced the spell projectile for absorb health (and any other effect using destruction.nif) as the orb would weirdly linger and also had issues with ORC's ambient occlusion
- greatly improved fps in fighters guildhalls by removing overlapping lights caused by the switchable lightsources mod causing previously "fake" lights to act as real lightsources. this might be a problem in more cells, but the issue was especially bad here due to the mod overhauling the fighters guild interiors.

## **2.3.1**

**Added**
- The Forgotten Isles Voices (ElevenLabs)
- Seamless - Robert Male - patches to support Seamless with armor/clothing from various mods
- Seamless - HGEC Female - patches to support Seamless with armor/clothing from various mods
- The Hist Rebodied
- Switchable Lightsources

**Updated**
- Join the Mythic Dawn Voices (ElevenLabs)
- Modern Security Overhaul
- AveSithis Engine Fixes
- Simple Inheritance

**Removed**
- Unequip Broken Gear - seems to have some issues
- Skip Vampire Popup - doesn't work well when auto run/sprint are also on shift
- Magic Magnitude Multipliers - unstable

**Changes**
- various improvements to sky, weather, and exterior lighting (especially at sunrise/sunset) - also affects water slightly since it reflects the sky color
- NPCs are less likely to use torches at night - should help performance in cities
- new blade sheathe/unsheathe sounds
- reduced skill points rewarded per level to 40 (was 50)
- increased skill point cost of increasing expert skills by 2, and master skills by 4
- removed highlight of objects from night eye
- intelligence now uses a progressive formula where the more you have, the more you will gain, with soft caps at 100 and 125. this results in lower magicka pools across the board

**Bugfixes**
- removed Take or Equip from controller profile
- fixed issue where npcs would treat Restore Health as a counter effect to fire/frost/shock damage
- fixed missing underwater log mesh
- fixed a couple random wilderness cells in Blackwood that didn't have the right water height, resulting in chunks of missing water
- Alval Uvani is no longer considered essential so he can be killed during the quest A Matter of Honor
- fixed bug that disabled left click in menus if you enetered the menu at low fatigue and below 25 athletics
- disabled container animations to fix conflict with loot menu requiring you to activate them twice to open the container menu
- fixed bug where Vicente Valtieri wouldn't give the polymorphic hemophilia disease to infect the player with vampirism during the Darkness Eternal quest

## **2.3.0**

**Added**
- Join the Blackwood Company + voice addon
- Join the Mythic Dawn + voice addon
- Join the Morag Tong + voice addon
- Oblivion Collectible Cards - Missing Cards Fix
- KillerHell Steel Shield Replacer
- Ronnie's Blade of Woe Replacer
- Aleswell No Refraction Fix
- Knights Infamy and Delay DLC patch
- Beggars Blessing - A Gift for Generosity
- Book Tracker Updated
- Grip of Steel - No Player Disarm
- Thievery in the Imperial City Voices (ElevenLabs)
- LootMenu NorthernUI DPad Menu Navigation Fix (Controller Profile)
- Scuffed De-Nock Arrows for NorthernUI (Controller Profile)

**Updated**
- Simple Inheritance
- Knights of the Nine - Revelation - Reasonable Flavor
- OOO Enhanced
- Unequip Broken Gear

**Removed**
- Mages Guild Quests
- Fighters Guild Quests
- Snowy Road to Bruma - causes a shit ton of landscape conflicts and it doesn't make sense for a traveled roadway to be covered in snow anyway. in the real world snow mixes with dirt to make mud/slush as people walk over it
- The Blackwood Company
- Muggrug's Bar & Grill
- Deadlier Creatures V2 - can cause crashes, also lowkey obnoxious
- Wilderness Monstrosities
- Guild Advancement
- NM's Nickorasu's 4K Mysterium Xarxes
- Cyrodiil Map with Elsweyr for Dynamic Map
- Bookworm - Mark Books as Read and Pick up Skill Books - really heavy mod for what it is, also breaks certain quests
- Nirnroot Glows - adding this many extra lights to an already busy scene is a recipe for performance disasters
- Cyrodiil Transportation Network - making city map markers available at the start of the game instead, serves little purpose with fast travel costing gold anyway and I think most people aren't even aware of this as an option

**Balance**
- spell cost scaling now has diminishing returns, no longer can you cast master spells for 1 magicka with high luck and magic skill
- rebalanced enemy hp and player damage to make early game a bit less punishing
- increased passive fatigue regen but also slightly increased costs for light attacks, jump, dodge, bash, and sprint - intent is to make waiting around for fatigue to occur less often while still keeping it something you think about
- reduced effect weather/setting has on elemental spell damage to 15% increase or decrease (was 25% in most cases) - while the mechanic is fine I think the effect swung too much both ways
- fatigue no longer regenerates while blocking or sprinting
- reduced maximum scaling allowed by the uncapper mod to 150 (was 200)
- casting spells now makes some noise, making them detectable by enemies
- reduced maximum magnitude in spellmaking menu to 150 (was 200)
- the Spy path spike traps can now be disabled after placing by activating them, and Concealment standing still timer shortened to 5 seconds, invisibility shortened to 15s but no longer is dispelled when moving
- detect life will no longer work on undead targets - use detect dead for this
- turn undead will no longer deal damage over time to undead - use damage for this
- feather will no longer prevent fall damage, or increase jump height - use slowfall, levitate, fortify acrobatics, or play one of the 5 variants of khajiit for this
- night-eye will now highlight flora, magical items, soulgems, scrolls, and traps in addition to it's normal effects
- reduced magnitude and duration of all turn undead spells
- the Solid Defense ability from the Guardian skill path now grants Shield and Resistance to Normal Weapons instead of Fortifying Block and Heavy/Light Armor to prevent leveling bugs with OblivionXP
- Spriggans no longer have a chance to reflect spells
- Spider Daedra no longer have a small reflect damage/spells
- "Hard" trolls no longer have spell reflect, or reflect damage
- "bone" and "flesh" undead now have a weakness to fire. "bone" undead no longer restore health
- liches no longer reflect damage
- many enemies which had some form of passive constant regeneration had this reduced by 50%
- Tower's Vigilance no longer burdens for 1000 points, instead it drains 50 points of speed and athletics. Reflect damage reduced to 10 points - the large burden effect could cause you to no longer be able to move even after the effect ended. this change ends up letting you still move, just very slowly for the duration
- Atronach's Thirst now has stunted magicka, passive reduced to 10 points of elemental & physical shield

**General Changes**
- added additional controller support without steam input - can now bash, timed dodge, timed block, and have intended fatigue drain holding a shot with a bow while using a controller ( still no favorites menu, but this is enough for me to discontinue steam input usage/support )
- arena raiments no longer have value
- set fBarterSellBase to -40 (was -20)
- alternate death mod will now check your infamy and fame, if your infamy is greater than your fame you will be teleported to the Hall of Lorkhan and take a toll from one of the daedric lords, otherwise you will respawn in the current hall of Shezarr and pick a penance from one of the Nine Divines
- Forgotten Isles quest no longer starts after you finish the sewer tutorial, instead it now starts after you begin the shivering isles
- vastly improved nighttime brightness
- increased brightness and radius of torches and lanterns by 25%
- huge creature drop and ingredient consistency patch between OOO/OOO Enhanced, MOO, and Cobl - no more duplicates of the same item, all unified
- removed the poorly placed smelters from OCRAFT I previously smashed into vanilla blacksmith shops. Made a new activator with the vanilla forge and bellows model, gave it the OCRAFT smelter script, and a base object swapper ini to turn every forge in the game to an interactable OCRAFT forge
- all city map markers will now be unlocked at the start of a new game - this is a replacement for Cyrodiil Transportation Network being removed
- added 8 new simple cooking recipes - these are 1 ingredient recipes using common items. still give an attribute buff but don't fill you up as much as the more complex recipes
- attribute buffs from food now fortify two attributes by 5 for 30m (was 10 for 10m)
- milk and sugar can now be purchased from publican merchants
- cows from MOO can be interacted with for milk
- total rework of the Amazon faction from OOO - now called the Briarborn, they are a faction of hedge witches and rangers who worship Hircine, with themes of ritualism and nature. They have new equipment, titles, and some also have the ability to transform into a werewolf
- removed normal maps from Oblivion Upscaled Textures BSA to reduce vram usage with little loss in visuals - 1.63gb of files removed
- shader visual and performance improvements

**Bugfixes**
- fixed invisible DB guardian
- fixed invisible spectral sailors in that one Anvil quest
- hand to hand damage now properly displays in the skill description
- "Recycling the Rubbish" quest from Kragenirs Death Quest will be properly marked as completed in the Progress Tracker.
- fixed several bugs related to the metamagic: empower ability from the warmage path
- added Porkchop (boar in Bloodworks) to player faction so he should no longer randomly become hostile and cause the entire cell to aggro to him
- disabled ORC's underwater culling - can cause objects only partially underwater to vanish
- fixed messed up UV's on goldbrand
- fixed vampires always being considered to be in sunlight no matter the time of day or whether they were in an interior
- alternate death mod now places you at the map marker of the wayshrine rather than the middle of the wayshrine itself, to prevent being stuck inside decorative static objects
- player is no longer forced to level up when loading a save with a level up pending
- fast travel is correctly disabled if you have no gold, and can no longer fast travel while sprinting as this gave a big discount due to the speed boost
- fixed Highwood quest being impossible to start, will start when you enter the Anvil worldspace for the first time
- DLC quests no longer require completing the sewer tutorial
- the birthsign menu will no longer reappear in the sewer tutorial since you chose this during character creation
- Frostcrag spire actually checks your skills and rank as intended instead of just joining the mages guild and sleeping
- fixed a unique warhammer that was floating in the last room of miscarcand and added its texture which was missing
- removed animated sparkles from metal bars as they have issues with OR ambient occlusion
- removed No Low Level Processing flag from Fighters Guild Porters added by the UOP, so they will unlock the fighters guild doors as they should
- MOO will no longer replace all parchments in the game with its own version as it's unused anyway, for compatibility with mods that rely on the vanilla parchment item
- enemies can no longer benefit from the master blade and blunt perk to execute the player as 1: being oneshot with little counterplay is terrible and 2: it bypasses the alternate death mod which is not intended
- added "IsOnGround" check to sprint script so player cannot just hold sprint while in the air while at low fatigue and use the animation reset as a way to avoid fall damage

## **2.2.1**

**Added**
- Fire retexture and ENB box remover for Shivering Isles
- Unequip Broken Gear
- s6o6t LORE - Oblivion Anymore - Creatures Overhaul - partially (no clanfears or dremora), also consistency patched with OOO and MOO creatures
- Honorable Arena
- Twohanded Sneak Attacks

**Updated**
- Improved Fighters Guild ENG
- Fighters Guild Quests Voices (ElevenLabs)

**Changes**
- actually no more giga detection bonus when sneaking with arrows
- backpacks no longer take an amulet slot and are also invisible - these effects are intertwined, cannot do just one so if you hate this make it known since many people asked me to make them wearable with an amulet
- tamed creatures are now essential
- different tiers of skeletal summons are now meaningfully different beyond stat changes - summon skeletal warriors, archers, mages, and a bone colossus
- blood spray/decals will be a bit larger/brighter
- reduced sun size
- increased magic skill gain outside combat by 50% for remastered leveling users
- Benirus Manor Basement now plays dungeon music
- removed all mod message spam in the top left corner when starting a new game
- removed recoil added by Supreme Magicka to destruction spells since there is a lot of overlap with Av Latta Magicka's perks and it was kind of annoying to fight against
- Bounty quests no longer complete when declining them so they cannot be exploited for experience
- new balancing philosophy for enchanting - caps are raised, but price is also increased substantially
- removed chameleon bonus from stealth skills, increased fatigue to +10 per skill (was +5)
- added 5 points of drain speed to backpack enchantment
- greatly reduced the value of capes and cloaks

**Bugfixes**
- fixed broken landscape near Leyawiin gold horse courier
- fixed player missing Whistle power
- fixed a few instances of record corruption in the bashed patch
- fixed sound spam from the Eye Adaptation power from the Spy path
- fixed npcs from newly added quest mods who had faces not compatible with OCOv2
- actually fixed guild advancement skill checks again for real actually
- removed Black Hand boots and gloves from marauder boss chests
- fixed random missing mesh on orc adamantium war mace (it's actually a 1h mace now)

## **2.2.0**

**Added**
- Skill Specialization
- Kragenirs Death Quest + voice addon
- Oblivion Collectible Cards + voice addon
- Shroud Over Stalrous Manor
- Order of the Dragon + voice addon
- Smoking Firesources BETA - Project Ambience
- Healing the Bald Ghost Npc's
- Elden Ring-Inspired Dodge Animations - Vanilla Conversion
- Remastered Attributes (optional) - not sure why this disappeared?
- Leveling through training only (optional)
- GPEngineFixes
- Wayshrine Map Markers - Redux
- A Champions Death - Death Alternative System (optional)
- Harvest Containers xOBSE
- Harvest Flora but using the xOBSE patch to not brick your save over time
- Better Injured and Death Bear Sound

**Removed**
- ODOS - Oblivion Display and Organization System - I have reason to suspect this mod contributes to instability, and almost all it's capability is introduced with more customization through the crafting system.
- Player Home Displays (ODOS) - ^
- Maskar's Unarmored Skill - as cool as it is to have a new skill, this mod severely imbalances the game by allowing mages, an already very strong class, to gain a permanent 70 armor. What's the point of heavy or light armor when you can get the same protection with no penalty to spell effectiveness? This is what shield and reflect/resist damage spells/enchantments are for, but instead you can put all your power into offense because you get almost max armor rating for free, and with a chance to avoid attacks on top. Not to mention how out of place it is when playing with OblivionXP.
- Loot Feed - it's kinda neat but I don't need to see what I already just looted pop up on the screen again - just not worth an esp slot
- Women Class Portraits - redundant since Class portraits diversified already includes class portraits of all genders and races
- s6o6t LORE - Oblivion Gates Replacer

**Updated**
- Reshade shaders to 6.7.1 version of Reshade
- Guild Advancement

**GENERAL CHANGES**
- enabled ORC's dialog patch to allow an easier time reading subtitles for unvoiced dialogue - dialog won't automatically proceed and requires a mouse click
- removed annoying sound that occured when sneaking with a chameleon effect active
- Simple Crafts item removed from starting inventory
- mildly increased interior brightness
- disabled MOO's dynamic dungeons - these are just terrible content
- re-enabled ability for actors to follow the player through loading screen doors (max 2) - originally disabled since I suspected it was contributing to instability but I'd like to try it again now
- increased base amount of bribe costs - to make speech just a bit more enticing and otherwise add a small gold sink
- decreased health of enemies below level 10 by 10% and increased health of enemies above level 10 by 10%
- disabled MOO's overwrite of min and max movement speed - this allows the formula from Combat Reshoveled to take effect based on movement direction tldr; it will be harder to infinitely kite enemies by running backwards and overall movement (especially in armor) is a bit faster
- disabled MOO's overwrite of min and max jump height
- increased effect of the strength of MOO's imperial legion faction on barter prices by 15%
- reduced available merchant gold by 25%
- increased value of repair hammers - again adding a tiny bit more gold sink
- reduced amount of automatic recharge on enchanted items from 100% of mysticism per hour to 25% - the auto recharge just completely invalidates soul gems which ends up removing a much needed gold sink from the economy
- reduced maximum skill points allowed in one skill per level to 10 (was 15)
- buffed each soulgems enchantment limit by ~15%
- reduced fortify attributes given from class specialization to 5 each (was 10)
- each point of endurance now gives 2.5 health (was 2)
- reduced barter value of most positive enchantment effects by ~15-20% - getting rich will take longer, but buying magic items in shops will also be a bit cheaper
- increased fast travel costs 3x
- consistency patched all Conjurer npcs added by OOO and MOO with Better Oblivion Crisis - Cultists Replace Conjurers - the Mythic Dawn will feel far more integrated into the world as a proper faction
- further refined/reduced available extra dialogue options - the menu will no longer be cluttered when your disposition for a topic isn't high enough, now extra dialogue topics will only appear when they actually have an answer

**BIRTHSIGN CHANGES**
Notes: some birthsigns had too much overlap with another, these changes seek to make each more unique
- the Atronach sign no longer has stunted magicka, nor fortifies magicka. instead they gain 15 points of each elemental shield and 15 points of normal shield. Buffed magicka siphon by 2x for all weapon types.
- the Lord lesser power now restores 8 health/s (was 6), passive now grants 50 health (was 75)
- Mage's Brilliance now fortifies 50 points of intelligence instead of 100
- Tower's Vigilance (lesser power) no longer grants reflect damage or resist normal weapons, instead it grants 50 points of shield. also fixed the taunt effect so it actually works
- reduced the reflect amount on Lady's Riposte to 30% (was 40%)

**MAGIC**
Notes: my idea of what a Mage should be is a highly versatile glass cannon with high damage spells, but low defense and some downtime. Previously they were very tanky thanks to the unarmored skill and magicka was basically a non-issue, these changes seek to address that.
- reworked magicka regen formula - lower regen overall, more dependent on willpower than before
- reduced amount of magicka per point of intelligence from 3 to 2 - in addition to magicka, intelligence also grants spellpower so it shouldn't be so good at giving raw magicka
- added global 10% cost increase to all spells
- reduced damage from enchanted staves by 15%
- starting destruction spells for frost and fire are now on target instead of on touch - this should help mostly in the early game when you are squishiest to stay at range
- spell projectile speed buffed by 10%
- non-crafted on touch and target spells now have a small 2yd radius just to make aiming a bit easier

**COMBAT**
- slightly increased weapon swing speed multiplier
- no more penalty debuff to using a shield, but the bonus to not using one has been increased to 10 speed and agility (the bonus to using a shield being a higher block %, armor rating, and extra enchantment slot). The bonus also no longer applies when a 2h, bow, or staff are equipped. Only 1h + empty hand.
- buffed amount of damage blocked without a shield to 70% effectiveness (~15% increase)
- nerfed archery headshot damage to 50% bonus damage and 100% while sneaking (was 100% and 200%)

**STEALTH**
- each stealth major skill now also grants 2% passive chameleon in addition to the fatigue bonus
- reduced aggro radius of enemies slightly so you shouldn't have to fight an entire cell as often
- arrows no longer give a huge detection bonus to enemies when fired

**Bugfixes**
- werewolf invasions have been disabled to prevent a specific crash. Random one off werewolves can still spawn
- actually properly disabled Supreme Magicka's sneak attacks via script edits instead of just configs to prevent weird issues, you can continue using magic sneak attacks from Av Latta Magicka as always
- consistency patched ghosts from OOO and MOO to use the new model replacer
- Black Hand clothing should no longer appear in random marauder boss chests
- fixed ambient occlusion issues with animated ingredients (fire/frost/void salts, ectoplasm, etc.)
- big container consistency patch fixing several quests that require you to put something back into a container - now that the dust has settled from when OOO decided to removed Harvest Containers I found some major consistency issues with my patching to fix it back then - missing/broken scripts, missing sounds, random mesh changes, etc. I took the time to re-patch every container in the game from scratch to ensure there are no more unwanted side effects.
- fixed mages and fighters guild cert quest no longer updating actually for real
- fixed bug where Delmar wouldn't finish making your staff for the Mages Staff quest
- fixed class skill perk bonuses not being re-added if you changed your race in the starting ship
- fixed bald hair bug on AMD gpus (thanks @ClarSco)

## **2.1.12**

**Added**
- Fleshy Pod Retextured
- NorthernUI (Imperial Theme) - Status Bars for Needs
- Realistic Sprint and Gallop Fixed and Polished
- DOWNPOUR - rain retexture
- Horse HUD Bars - Standalone
- Elsweyr Anequina - Khajiit Compatibility
- OCO - Elsweyr Deserts of Anequina Patch

**Updated**
- Modern Security Overhaul

**Changes**
- ORC 1.9.3 is now used in both profiles, 3.1.1 has been removed
- disabled ORC rain for more performance friendly vanilla rain with the DOWNPOUR retexture
- small visual and consistency improvements to reshade/ORC preset
- greatly decreased sleep/wait time
- removed relation descriptions from race descriptions. They cause the description to be cut off for the controller profile and no one is ever choosing a race based on these at all anyway
- reworked lockpicking to what I believe will be a best of both worlds. Security and Luck can still allow you to instantly unlock a locked object, however if you fail it will revert to the minigame, instead of forcing you to continue to sit there and spam interact.
- various small tweaks and improvements to the controller profile and hud
- reworked Shadow's Cloak (shadow sign passive) since the damage magicka portion is causing a bug with supreme magicka's sneak attacks and cancelling itself, and also pretty useless when you can use the lesser power for invisibility at will anyway. Now called Shadow's Embrace, it restores 1 point of health/s and fortifies 25 points of speed while crouching. I think this could be interesting as it gives an accessible way for stealth builds to restore health while also making the sign a bit more versatile and unique.
- Mage's Brilliance (mage sign lesser power) now fortifies 100 points of intelligence rather than magicka since intelligence will also increase spell magnitudes for the duration
- buffed Lover's Kiss to charm 35 points (was 15)
- spell absorbption works again like vanilla where it will fully negate an attack when it absorbs a spell (rather than only restore magicka when it absorbs)
- reworked hand to hand damage to be more viable at all stages of the game. the amount of damage added by gauntlet weight and elemental shields has been reduced, while the base damage has been buffed substantially, keeping in mind it also has the benefit of frequent knockdowns due to damaging fatigue.
- nerfed snake & scorpion poison duration

**Bugfixes**
- added "allow repeated stages" to fighters and mages guild cert quest which should hopefully fix instances where the quest would stop progressing
- fixed clipping enchanting station in anvil mages guild
- fixed bug causing dismount animation to get stuck
- removed bandit and maruader faction from foxes which was causing them to be aggressive
- fixed a multitude of issues and inconsistencies introduced by the new religion system by conducting a massive script merge between multiple mods
- fixed a variety of broken meshes in OOO Enhanced that would appear as missing in-game
- fixed wandering priests at the wayshrines missing some voicelines and consistency patched their outfits to match those of the priests in each chapel

## **2.1.11**

**Added**<br/>
- Fully integrated and supported controller profile with NorthernUI

**Updated**
- Crash Logger Improved
- OCRAFT - Stations for Sale
- Base Object Swapper
- Oscuro's Oblivion Overhaul
- OOO Enhanced
- Join the Order of the Black Worm
- Simple Inheritance
- Companion Vilja - Non-Companion Voices

## **2.1.10**

**Added**
- Loot Feed

**Updated**
- Unique Landscapes Compilation
- Better Cities
- OOO
- OOO Enhanced
- Hackdirt The Deep Ones
- Crash Logger Improved
- Simple Inheritance

**Changes**
- tweaked shadow settings to improve performance in some interiors
- made dungeon water look a bit better
- reworked enemy health scaling to be less extreme

## **2.1.9**

**Added**
- Realistic Player Dialogue Overhaul - Remastered and Expanded
- Devotion - Blessings Remastered
- Diseased Bedrolls
- s6o6t LORE - Ghost Replacer
- QZ Easy Menus Update

**Updated**
- OOO Shivering Isles
- The Forgotten Isles - A Large Shivering Isles Expansion
- OOO - Oscuro's Oblivion Overhaul - Updated
- OOO Enhanced Missing Resources

**Removed**
- Menu Controls Modernized

**Changes**
- removed individual quest log entries for each skill for the fighters and mages guild skill checks to prevent quest notification spam
- disabled many repetitive and uninteresting extra dialogue topics from cluttering the dialogue window, reworded others
- replaced all instances of the "Playing Dice" misc item added by Better Cities to a useable version of playing dice used by Gamblers of Cyrodiil
- removed some lights from the chapel of julianos to improve fps in the cell

## **2.1.8**

**Added**
- Old BSA from OOO, since they removed several meshes from the new version that are still being used
- s6o6t LORE - Oblivion Gates Replacer
- s6o6t LORE - Storm Atronach Replacer
- The Forgotten Isles - A Large Shivering Isles Expansion

**Removed**
- Rainbow Argonians
- Skyrimized Followers

**Updated**
- OOO Enhanced

**Changes**
- greatly increased the effect of luck on the lockpicking formula (doesn't add rng, it's still a pass/fail. it just scales much better towards making you pass)

**Bugfixes**
- finally actually fixed giant blocky enchantment visuals
- fixed SI intro quest initiating on game start
- fixed ugly water in the shivering isles

## **2.1.7**

**Added**
- Harvest Containers (only the meshes, since OOO decided to remove them without updating the file paths for all containers)

**Changes**
- increased all weapon damage by 15% (enemies and player)
- buffed the starting mysticism spell weak vitae siphon to absorb 6 points of health over 2 seconds (was just 6 points per cast)

**Bugfixes**
- fixed bug that could cause attribute and skill points to not be saved on levelup

## **2.1.6**

**Updated**
- SB Arrow Master
- Maskar's Oblivion Overhaul

**Changes**
- renamed "Hell Hound" from OOO to "Kynhound" to better fit the setting
- disabled key to toggle status bars for needs
- the slaughterfish chowder recipe now requires corn instead of scales
- reworked altar/wayshrine buffs, will no longer cure disease, restore health, or restore attributes. however, the pilgrim npcs added by OOO near each wayshrine will now offer healing, cure disease, and restoration services from Oblivifall - Losing My Religion
- tamed pets are no longer essential
- reduced npc per level health mult to 2x (was 3x)
- reduced exploration xp by 33%
- slightly reduced reading xp (books that gave 25xp will now give 15xp)
- increased cap on attribute and skill points able to be spent per level-up on one attribute or skill to 10 (was 5) and up to 15 for skills (was 5). The intention is to create more interesting choices (do I put all my points into one thing, or diversify a bit?) rather than just slowly level up the same few things at once.
- increased skill points rewarded on level up to 50 (was 35), however the amount of points required to increase a skill by 1 will now increase by 1 each time it reaches a new level of skill mastery (ie. a journeyman skill would cost 1 extra point compared to apprentice, an expert skill would cost 2 extra points, and master 3). The intention is to get builds going a bit sooner and allow a baseline level of proficiency in more skills but still require longterm commitment to truly master a skill.
- nerfed damage and increased magicka cost of flame atronach fire balls

**Bugfixes**
- fixed nude Mythic Dawn Leader


## **2.1.5**

**Updated**
- SB - Arrow Master
- Simple Inheritance

**Changes**
- updated dremora seducer appearance and race description
- reduced sprint fatigue cost to 15 (was 20)
- improved underwater visibility
- reduced minimum amount of athletics skill needed to avoid light attack penalty to 25 (was 50) and reworked the formula to determine the minimum amount to no longer have a base value, but instead scale more with weapon weight (0.35 * weight, was 10 + 0.15*weight)
- increased power attack delay timer to 0.175 (was 0.125) to avoid instances triggering a power attack when you didn't intend to

**Bugfixes**
- fixed missing pond in the Arboretum
- added block in combat script to re-enable left click if the player enters a menu, while keeping it disabled if the menu is a crafting menu to prevent withdrawing infinite crafted items with no material cost

## **2.1.4**

**Added**
- Simple Inheritance

**Changes**
- slightly modified detection settings - goal is to improve performance in areas with many actors and decrease chances of aggroing an entire cell
- reduced attributes awarded on levelup when oblivion xp is disabled to 10 (was 12)
- disabled lod shadows, noticeable performance improvement in cities and exteriors
- buffed the altmer researchers in Belda

**Bugfixes**
- fixed missing desk mesh
- fixed being unable to enter correct arena for infinitum compendium quests
- fixed ayleid well light and sound not disappearing when activated
- fixed landscape tear near rimmen

## **2.1.3**

**Added**
- Combat Additions (only the optional animation files, third person only)

**Updated**
- SB - Arrow Master
- Oscuro's Oblivion Overhaul Updated
- OOO Enhanced

**Changes**
- reduced amount of food loss per hour to 5 (was 30)
- reduced well fed threshold to 50 (was 60)
- reduced power attack delay to 0.125 seconds (was 0.250)
- looting coffins no longer gives you a point of infamy

**Bugfixes**
- greatly reduced the amount of lightbulbs in the bloodworks as this could cause a rare crash when re-entering after an arena match
- the Frostcrag region can no longer have weather from the Shivering Isles
- fixed typo in Blunt master perk description
- fixed infinite summon limit
- fixed grey seam on some female clothing that showed skin

## **2.1.2**

**Added**
- Diverse Liches (Modders Resource)
- OOO Enhanced Better Dungeons Patch
- Menu Controls Modernized

**Removed**
- Supreme Magicka - Levitation Cloud Fix
- Customizable Magic Progression - redundant with changes to Supreme Magicka ini
- QZ Easy Menus Update - redundant with Menu Controls Modernized
- Loot Feed

**Changes**
- disabled Bloodmoon weather change
- moved the Cyrodiil Transportation NPC at the Bravil, Anvil, and IC docks and disabled their boats to save draw calls in these areas
- disabled clutter/nature across from the Bravil docks to reduce draw calls in the area
- disabled a handful of lights in the exterior of Miscarcand to improve fps in the area
- disabled a handful of lights in Leyawiin Castle to improve fps in the cell
- Crazed and Mystical imps now just drop regular imp gall instead of crazed/mystical imp gall to cut down on the amount of random clutter items
- City topics will now only appear for npcs who live in that city
- reduced exploration xp by 25%
- disabled glowing flame effect on summoned creatures from supreme magicka
- enabled skill xp progression in Supreme Magicka, this will also make spamming spells out of combat to power level less effective than using in combat (only has an effect when oblivion xp is disabled)

**Bugfixes**
- disabled amazons and bandits residing in the mines overhauled by Productive Mines so they would stop murdering the miners
- lowered an Ayleid altar outside Trumbe and a chest inside to no longer be floating
- bears can no longer cause diseases, to prevent a rare crash
- reverted bound armor appearance to that of vanilla as ooo enhanced replaces it with missing resources
- fixed some cloaks hiding your characters hair

## **2.1.1**

**Added**
- Status Bars for Needs - Vanilla and Darn Retexture
- Extended UI - Vanilla and Darn Boss Bar Retexture

**Changes**
- heavily reworked OblivionXP settings and it is now enabled by default - the curve scales much more evenly and is much lower overall at higher levels. Quests reward much more xp compared to anything else.
- renamed "Thugs" from MOO to "Bandits" and "Looters" to "Marauders" to avoid inconsistencies with dialogue, quests, and level design from other mods
- removed "The Luggage" system from Cobl
- disabled all of the fake chalice's from that one mages guild quest
- moved levelup icon to be beside the compass

**Bugfixes**
- fixed broken Mages Guild Pupil robe mesh
- fixed player controls staying disabled after mankar camoran finishes his speech
- reverted changes to the fighters guild Witchcraft quest from a few updates ago - if you get lost in the labyrinth, you can now follow the trail of lights for a guaranteed pathway through. added a quest stage to explain what happened and to suggest following the lights.

## **2.1.0**

**Added**
- Performance Sound
- Combat Stance Reanimation - a custom preset
- Mysticism Auto Recharges Weapons
- Maskar's Unarmored Skill
- Magicka based enchantment limits
- Supreme Magicka Update
- Simple Horse Utilities

**Updated**
- Better Cities

**Removed**
- MoreHeap
- Fundament
- PSO - Pickpocket Skill Overhaul
- FEA - Fundament Enchanting Addons
- Alex's Simple Mark and Recall Spells - redundant with Supreme Magicka
- Fleshed out Necromancers - redundant with Supreme Magicka
- Horse Gameplay Overhaul
- Retexture Diverse Female Faces for OCOv2 - And some cleaning to the others

**Changes**
- downsides to shields now only buffs the player when they aren't using a shield, there is no more penalty to having a shield equipped
- changed Lord sign passive to 75 points of fortify health instead of % regen as I believe the script that controlled the regen could cause crashes. also reduced weakness to fire to 25% (was 50%)
- The Shadow lesser power now also grant telekinesis, which has many new applications thanks to Supreme Magicka
- removed intelligence and willpower requirement from progressing in the mages guild as this was never an intended requirement
- re-enabled heap mode in ORC
- changed the rock texture used in the cliffs of anvil to use a beach rock texture instead of the jerral mountain rock texture so there aren't snow covered rocks on the beach
- removed init message from AV Uncapper
- removed diminishing returns on various magic effects since most of them are already hard capped to a certain value, also may solve some crashes with creatures that have 0 magicka applying diseases
- removed some lights in the chorrol chapel of stendarr to improve performance in the cell
- added new and reworded existing loading screens to explain some of the new magic mechanics ingame
- improved fps in Leyawiin substantially by removing clutter objects placed outside the walls
- pawnbrokers and general traders may now sell paint mixing bowls, blank canvases, and easels which act as supplies and a crafting station to make paintings
- added over 100 new crafting recipes for furniture and decorations - furniture can be crafted at a workbench, and carpets and tapestries at loom stations
- changed position of weapon and spell icon on hud to match the hand used in animations
- removed the imperial furniture store, since the majority of the items can now be crafted
- absorb effects are now part of the mysticism school, as in morrowind
- replaced Great Helm model used on guards with the Plate Helmet model from OOO Enhanced

**Bugfixes**
- disabled LODCut in ORC as this could cause stutters and visual bugs
- fixed floating ayleid castle east of Anvil
- fixed an oblivion gate rock east of anvil that would appear regardless if that oblivion gate was active or not
- fixed fletching jig appearing in leveled loot
- removed tinkering kit recipe
- consistency patched all NPCs (again) to make use of the update from OOO Enhanced - new gear should appear more often now
- fixed water having no transparency near shoreline (set bUseWaterDepth=1 in oblivion.ini)

## **2.0.14**

**Changes**
- reworked many lore dialogue options, making the conditions more strict so that when they appear they are always relevant to that specific npc, and rewording the topics to not get in the way of actual important ones
- the fighters guild members that appear during the Blackwood Company questline will now wear the fighters guild uniform and not random leveled armor
- various shader/visual improvements
- made culling settings stricter inside cities to improve performance
- slightly improved performance in some interiors by adjusting shadow point light settings

**Bugfixes**
- fixed yellow/green flame effects
- fixed missing meshes in sleepy creek village
- fixed numerous issues with missing dialogue, stuck quest progress, crashes, and conflicts with other mods during the Blackwood Company questline

## **2.0.13**

**Updated**
- Maskar's Oblivion Overhaul
- OOO Enhanced

**Changes**
- replaced ORC's heap settings with MoreHeap as it appears to be more stable
- replaced the "nix-hounds" in Caldera with durzogs from MOO - no more green skinned wolves

**Bugfixes**
- fixed arena having a black skybox

## **2.0.12**

**Updated**
- ORC to 3.1.1

**Bugfixes**
- fixed bug which could cause Highwayman to spawn with infinite health if the player was below level 5

## **2.0.11**

**Updated**
- ORC to 3.1
- Join the Order of the Black Worm

**Removed**
- Emmett LaFave Oblivion Inspired Music

**Changes**
- disabled Skaal Werewolf hunters from spawning as scripts associated with this faction could cause the game to crash

**Bugfixes**
- fixed weird yellow reflections in Blackwood
- fixed lighting in temple of the one

## **2.0.10**

**Added**
- High Fantasy Cyrodiil Caves
- Join the Order of the Black Worm Voices (ElevenLabs)
- Water 17
- Emmett LaFave Oblivion Inspired Music

**Updated**
- Glowing Nirnroot

**Removed**
- 2020 Retexture Project - Caves
- Retextured Caves and Mines Doors

**Changes**
- enabled dynamic window reflections
- disabled ORC water & underwater shader (so many bugs)
- reworked the quest "Witchcraft" in the Fighters Guild. The witch can no longer banish you to the labyrinth, and is a straightforward kill and collect quest with a reasonable amount of hp. Also gave her a new more witchy outfit instead of generic robes.
- Glenmoril witches will now wear the "Shaman Robe" from OOO Enhanced instead of generic lower class clothing

**Bugfixes**
- fixed Anvil towers lod mesh using towers from Cheydinhal
- removed animated sparkle from gems and nuggets to avoid ambient occlusion issues with OR
- removed duplicate weapons from some skeleton enemies

## **2.0.9**

**Added**
- WalkBlessed
- katkat TW3 Bears
- Ayleid Ruins Fixed - Mesh Replacer and Modder Resource - when did I even remove this?

**Removed**
- No Inventory On Alt-Tab

**Changes**
- improved shader visuals
- improved some weapon enchantment visuals to be less bulky
- recolored goblin skin to be more green and less yellow
- recolored orcs to be more green and less grey/brown
- recolored argonians to be more red and less orange/yellow
- recolored storm atronachs to be blue instead of orange
- desaturated textures from rainbow argonians
- adjusted lighting in the starting cell so you can better see character eyes

**Bugfixes**
- tweaked sneak settings so player won't aggro an entire cell as easily
- disabled first person body in ORC
- set CSHook = 0 in ORC - maybe more stable?
- edited some dialogue conditions referring to kvatch and the emperor's assassination so they can only occur when the player starts the mq

## **2.0.8**

**Added**
- Enhanced Vegetation - Darker trunks
- Race Balancing Project - just textures and meshes
- Welkynd and Varla Stones Glow
- Nirnroot Glows
- Doomstones Glow
- Ayleid Wells Glow

**Removed**
- Custom Enhanced Camera - redundant with ORC 3.0, buggy
- Additional OR Effects - incompatible with ORC 3.0
- Better Underwater and Night eye shader for OR - incompatible with ORC 3.0
- WalkBlessed - incompatible with ORC 3.0
- OOO Extended - buggy and outdated, most features have been replaced by OOO Enhanced
- Glowing Wonders

**Updated**
- Crash Logger Improved
- Oblivion Reloaded Combined

**Changes**
- added basic fishing rod and fishing guide to common clutter leveled lists
- the ability of ayleid wells to restore health and magicka will now reset once per day even if the player has already collected the one time magicka buff, primarily for atronach players
- cloaks now give frost resistance instead of frost shield
- improved Oblivion realm visuals

**Bugfixes**
- restored OOO wildlife decisions script
- fixed crash which could occur east of anvil approaching the wayshrine of akatosh caused by corrupt pathgrid


## **2.0.7**

**Added**
- Redguardians
- Replacers for Redguardians and Better Looking Redguards
- Retexture Diverse Female Faces for OCOv2

**Removed**
- Waterfalls replacer
- Remade Vanilla Male Undergarments
- OCO Face Updater
- Oblivion Stutter Removed, re-enabled ORC heap mode - needs more testing

**Changes**
- actors may no longer flee from combat on low hp as this is potentially causing crashes
- actors may no longer follow the player through doors as this is potentially causing crashes

**Bugfixes**
- made Contingency (Mage's Brilliance) trigger more reliably and also fixed an issue that allowed the stored spell effect to stack per enemy that entered combat with the player
- fixed argonians not using the tail and claws from enhanced beast races
- cleaned up some clipping at the temple of the ancestor moths
- cleaned a dozen various plugins to convert deleted records into disabled
- potentially fixed Av Latta Magicka crash when trying to remove a stuck scripted effect on a deleted activator
- fixed magical stones missing lods

## **2.0.6**

**Added**
- Magic Magnitude Multipliers
- Customizable Magic Progression
- Night Sky Fire and Ice
- Oblivion Stutter Remover - replaced the heap mode from ORC as in testing it appears to be more stable

**Removed**
- Decorator Assistant - redundant and can cause crashes with Enhanced Grabbing
- Let People Speak - causes crashes
- Ragdolls for Oblivion - pretty sure this can cause crashes
- Channeling Staves - redundant
- Glowing Plants & Mushrooms
- Best Combined Night Sky

**Changes**
- Intelligence will now also scale spellcasting magnitude by a percentage. Attribute description adjusted accordingly. You can view the amount in the misc stats screen.
- Willpower will now also scale magic resistance (or weakness if below 25) by a percentage. Attribute description adjusted accordingly. You can view the amount in the misc stats screen.
- Spell magnitude is now increased by 10% when wielding any staff, and decreased by 10% when wielding a weapon or shield. There is no penalty or bonus when empty handed.
- made speed or agility slightly more important when calculating attack speed
- Hoarfrost Castle quest will now only start if the player is in Chorrol or Bruma, or if the player visits the castle
- Highwood quest will now only start if the player is in Anvil or if the player visits the farm
- nerfed essential death time from 60 to 15 seconds so you don't have to wait around if an essential quest npc goes down
- readded old snow texture, edited snowy rock textures to blend better
- renamed "tunic of the dead" and "hood of the dead" to "necromancer robe" and "necromancer hood" since that is their base form and so it is more clear that's what you're meant to turn in at the necromancer robes box in the mages guild
- can no longer close menus with space to allow using a space in naming custom enchanted items. now can use esc in addition to right click
- buffed the infinitum compendium mages guild beast research boss to a minimum level of 15 instead of 1

**Bugfixes**
- silver veins no longer can drop platinum and gold veins can no longer drop copper
- fixed bug preventing you from closing the inventory menu
- removed follow dialogue from random nameless mages guild npcs
- fixed remaining lighting/fog issues in cells that I missed after removing All Natural in 2.0.4 (mostly Oblivion Gate interiors)

## **2.0.5**

**Added**
- Tales from Elsweyr Anequina Rev's Redo
- Tales from Elsweyr Anequina Rev's Redo Voiced
- Tales from Elsweyr Anequina Rev's Redo FIXED
- 2020 Retexture Project - Trees and Shrubs - Handpicked

**Removed**
- Tales from Elsweyr Anequina
- Lush and Gaudy Demonic Frippery

**Updated**
- OOO Enhanced

**Changes**
- general shader visual improvements
- buffed secondary damage magicka and fatigue effects of elemental spells 4x. added extra second to fire burn duration
- nerfed damage from elemental weapon spells by ~20%, increased base spellmaking cost 1.45 -> 2.0
- nerfed enchantment damage by 30% ~ the difference between an enchanted and unenchanted weapon is extremely large, to the point most enchantments more than double your damage output. this change is intended to weaken the player in late game and allow me to move more power into the base weapon damage. it also makes non damaging enchantments more attractive since they were not touched. enchantments are still powerful, there is just less of a night and day difference.
- buffed base weapon damage by 10%
- buffed arrow damage by 25%
- marksman fatigue loss reworked. now scales 3 to 0 from novice to expert (was 5 to 0 from novice to master)
- reduced player confidence from 100 to 65 (this affects how likely enemies are to flee on low health)
- made block less op, base weapon block amount is now 50% (was 75%), hand to hand now 37.5% (was 75%), shields are now 50% more effective at blocking than no shield (was 25%), and timed block window reduced to 0.3s (was 0.5s)
- reduced power attack fatigue mult from -50 to -35
- increased moonlight brightness
- imperial legion battlemages will now wear red hoods
- imperial legion foresters outfits patched for consistency between different mods
- replaced op items in the Thieves Guild HQ - Unhealthy Competition safehouse
- nerfed speed bonus from the steed doomstone power so the camera doesn't bug out so much when using it
- dungeon traps are now significantly more deadly
- reduced draw distance settings in cities so performance should be a bit better in them
- removed excerpt on guild guides in the book "An Overview of Travel in Cyrodiil" since this method of transportation is something you unlock later through a quest reward, not as a default
- resculpted the landscape around frostcrag spire so the mountain isn't so ugly when the tower is too far to display
- kvatch sigil stone will no longer blast you with shock spells
- removed "Punished Seducers" from leveled lists
- recolored existing and added one new grass type to the gold coast

**Bugfixes**
- gave Meersmark (the dunmer vendor at the tent in the Waterfront) a new shirt so his skin seams won't be so apparent
- changed texture on the tail for Ohmes-raht so they don't have a nasty skin tail
- fixed Talos Bridge and Weye having Frostcrag location tag
- fixed steel shield in hand not matching the model for the steel shield on your back
- disabled raider boss in Arpenia so that during one of the quests for the Blackwood Company an npc won't be killed by the boss and soft lock the quest
- fixed crash which could occur when attacking a power attacking creature
- fixed crash which could occur when an npc summoned a zombie, skeleton, or bear
- fixed invisible peg leg pants
- fixed black background on anequina palm tree leaves
- fixed kotn priory mesh having purple windows
- fixed lighting in Reaper's Sprawl in the kvatch oblivion gate
- fixed bug which could cause Menien to be unable to leave his cage if the player chooses to rescue him
- fixed issues with the camp outside kvatch not moving into the city after closing the oblivion gate and starting kvatch rebuilt
- changed silver and gold nugget models to avoid ambient occlusion issues with ORC
- fixed invisible gold bars in the IC bank
- fixed landscape hole at Anvil cliffs
- fixed landscape at the Order of the Hour HQ
- fixed some inconsistencies with weather colors and lighting in different regions

## **2.0.4**

**Added**
- Better Underwater and Nighteye Shaders for Oblivion Reloaded
- Improved Fighters Guild Patches
- new snow and anvil street textures which blend much better
- BAF - Beast Argonians Forever Early Version

**Updated**
- OOO - Oscuro's Oblivion Overhaul - Updated ESPs
- OOO - Oscuro's Oblivion Overhaul - Updated (Unofficial patch)

**Removed**
- All Natural
- Interior View Distance
- Disable Detect Life During Dialogue - doesn't work with Av Latta Magicka

**Changes**
- removed particle shader from detect life and detect dead to make it less obnoxious
- maximum effectiveness of Charm spells is limited, depending on caster’s Illusion and Personality and target's Willpower
- moving while having Invisibility effect will stop natural Magicka regeneration
- nirnroot now has 100% harvest chance by default so Sinderion's quest isn't total ass

**Bugfixes**
- recentered UW hud preset
- fixed level design conflicts in Sercen between The Ayleid Steps and Ayleid Ruins Overhaul
- fixed warrior and tower powers being greater instead of lesser
- fixed some starting choices still giving 10 instead of 5 healing potions
- fixed clipping conflicts in bravil fighters guild basement
- moved enemies in Rielle so player isn't gangbanged immediately upon entering
- improved rain performance
- fixed anvil notice board clipping with stone wall
- remade city/draw distance settings, much lighter impact overall and potentially fixes excess string/save bloat

## **2.0.3**

**Added**
- Rainbow Argonians
- Remade Vanilla Male Undergarments
- AI Enhanced - Ruined Ruins

**Updated**
- Maskar's Oblivion Overhaul

**Removed**
- Improved Barter Calc Gold - redundant feature in MOO v5 and MOO does it better anyway
- Drifting Mists - poor performance and too bright to look good in most situations
- used xedit script to remove 30% of all coconut palms, they are just too numerous and also hurt performance
- Qarl's Redimized - redundant
- glowing cave mushrooms

**Changes**
- shader and visual improvements
- added new default hud configuration for normal and ultrawide
- light attacks now have a minimum fatigue requirement to use, scaled with weapon weight, that gets removed at journeyman athletics. this means you can no longer light attack until you regen over the threshold unless you have this skill level.
- enemies can turn again during light attacks, this change will make it more difficult to simply hold strafe and auto win against most enemies. power attacks are still movement restricted
- increased torch and lantern radius 2x
- imperial luck passive will now only trigger vs humanoids (aka other playable races)
- disabled guar spawns
- removed the spectral soldier in vilverin
- spell scribing key changed to C to avoid conflict with spell favorites menu
- reduced brightness of turn undead effect
- replaced the fake enchanting altar at the Warlock's Luck at the Waterfront with a real one
- removed annoying music in oblivifall cathedrals
- Knight Commander Percy from Better Cities who roams the Waterfront and Temple District will now wear a set of Kynaran Order equipment from Oblivifall
- Mazoga now wears a set of White Stallion Knight armor from Better Cities

**Bugfixes**
- fixed issue which could potentially cause purple square snow
- fixed some capes which were making people bald
- fixed gold trim on imperial palace helmet not matching the trim on the rest of the armor
- moved a terrace in Bruma to prevent z-fighting
- removed scamp in the vilverin puzzle room so the skeletons won't aggro it through the walls and stay locked on to it
- fixed jerky third person camera movement when moving diagonally/uphill and other 3rd person offset improvements
- fixed loot menu config for normal monitors so it doesn't run off the screen
- fixed crash which could occur when leaving the arena after a match
- fixed invisible Cuirass of the White Stallion, Dragonskin Cuirass, Gauntlets of Fury, and Gloves of Wrath
- fixed bug which could cause pitch black foliage in certain interiors
- fixed bug which could cause a random tumbling sound around the player
  
## **2.0.2**

**Added**
- Qarl's Redimized - only fort textures
- Enhanced Sounds Overhaul

**Changes**
- improved underwater visibility
- Luck can now be leveled just as quickly as other attributes
- reworked class specialization and skill bonuses. Magic now fortifies Intelligence, Willpower, and Personality +10, Stealth fortifies Speed, Agility, and Luck +10, and Combat fortifies Strength and Endurance +10 and adds +1 attack damage. Skill bonuses now give +5 to health/mag/fatigue instead of +10.
- reworked enemy health and player damage scaling to reduce impact of additional flat damage added to all attacks. this mechanic is included to reduce chances of enemies becoming too health spongey, but was a bit too powerful and overshadowed your base character stats. Overall should feel very similar but slightly harder to kill high level enemies at low level.
- turned off MOO level scaling, something I forgot to do when updating to v5. this means average enemy level should be lower.
- nerfed multiplier to the attacker gauntlets' armor rating added as physical damage to hand to hand from 4x to 2x
- nerfed duration of khajiit bleed passive from 5 to 3s and how much % max health damage it will do per stack from 1% to 0.75%. Sneak attacks now apply a full 3 stacks of bleed. Can no longer apply to blocking targets.
- removed some starting spells from each magic school when chosen as a major skill so each will only give 2-3. there were far too many being added and it cluttered up the menu with spells you had no intention of using for magic classes
- reduced number of starting health potions from 10 to 5
- nerfed argonian regen while in rain/water from 3/s to 2/s
- applied secondary elemental damage effects (drain speed, dmg health, damage magicka) to equivalent staves and scrolls. frost will now damage fatigue instead of drain speed
- reduced sprint fatigue cost by 2/s
- reduced jump fatigue cost to 15 (was 22)
- reduced sneak penalty applied to the player while in combat from 50 to 35
- increased maximum jump height from 140 to 164
- increased gravity force from 80 to 120
- bow fatigue costs now scale all the way to skill 100 instead of simply halving at skill level 25. at 100 marksman it will no longer cost fatigue to hold a drawn bow.

**Bugfixes**
- fixed a few missing snowy rock meshes
- fixed several conflicts with the Blackwood Company questline
- fixed Saudildorume in the Cheydinhal Newlands Lodge constantly force greeting the player after accepting his quest
- SNIFF-ed and Ordenador-ed textures and meshes from KOTN Revelations
- fixed class and specialization perks not being replaced if you changed your class with the passport
- fixed Leyawiin Lazy Cat Tavern missing mesh
- fixed issue which could cause extreme fps drops in Vilverin

## **2.0.1**

**Added**
- Oblivion Upscaled Textures BSA
- Witcher 2 Steel Armor Replacer

**Updated**
- Lore Dialogue 300 Voices

**Removed**
- Really Textured Normal Maps
- Qarls Texture Pack III Redimized - QTP3 R

**Changes**
- doomstones that correspond with a birthsign now offer a powerful and unique greater power themed for that birthsign. Sort of like an ultimate ability that you unlock through exploring the world. The powers use the same effects as this mod https://www.nexusmods.com/oblivionremastered/mods/2183?tab=description
- reworked existing birthsign powers into lesser powers, with a kiss/curse design philosophy. Also rebalanced some passives accordingly to fit better into the complete package.
- replaced many messageboxes with more convenient messages, similar to https://www.nexusmods.com/oblivionremastered/mods/141?tab=description but integrated for the modlist
- increased the frequency and pace that MOO regional factions will spawn and start invasions
- removed book writing kits and other handheld MOO crafting items as they are obsolete with OCRAFT
- added ownership and locked the bank vault door in Leyawiin
- run key is now left-alt instead of G, so galloping with horses is more convenient
- disabled Restore Magicka effect from being used in spellmaking
- integrated materials from OCRAFT - Cobl Glue into MOO's leveled lists
- integrated OCRAFT ingots into Productive Mines leveled lists
- reworked and added several new cooking recipes
- added recipes for lamp oil and to convert lanterns into lamp oil
- can use space to quickly exit most menus/messageboxes
- few sneak settings changed - max detection range reduced, can detect sound slightly more easily if player is los, skill mult increased (sneak skill matters more in relation to light and sound both on the detector and detected)
- reduced minimum level for bandit bosses from 13 to 10

**Bugfixes**
- fixed skeleton key not working with new security system
- made purchaseable cows require empty buckets to milk and provide milk from OCRAFT for crafting
- fixed some sheep from unique landscapes being unable to be sheared for wool
- fixed invisible Akatosh cuirass and gloves (lingering bug from previous Better Cities mesh update)
- reworked lighting in the Order of the Hour HQ in the Temple District to be less blinding
- moved Mysticism study book in Leyawiin Mages Guildhall to non-clipping location
- fixed missing pickaxe mesh

Details on Birthsign Changes

Birthsigns which damage an attribute will damage the attribute permanently until it is restored through potion, spell, ingredient, or visiting a chapel shrine. This is done to create a soft cooldown without a hard once per day limit, and to create more opportunities for roleplay.

- Apprentice - Those under the sign of the Apprentice regenerate magicka quickly, but their spells sometimes sputter out of control (5%). They can use the Apprentice's Folly lesser power to enhance their spellpower (30%), at further risk of mishaps (15%) for 30 seconds.
- Atronach - Those under the sign of the Atronach have great wells of magicka (+150), but do not regenerate magicka on thier own. Instead, they siphon magicka with their melee attacks. They also gain the lesser power Atronach’s Thirst, which grants 50% spell absorption but damages their own magicka reserves over 30 seconds (3/s).
- Lady - Those under the Sign of the Lady have improved willpower and restore fatigue (40 points) when they perform a well-timed block (within 0.5s). At will they may use the Lady’s Riposte, reflecting incoming weapons and spells (40% for 30s), but damaging their personality (2 points).
- Lord - Those under the sign of the Lord regenerate health (3%/2s) over time, but are vulnerable to fire (50%). They also gain the lesser power Lord’s Vigor, restoring health (6/s for 15 seconds) but gaining weakness to magic and normal weapons (100%) for the duration.
- Lover - Those under the sign of the Lover have improved personality (+15), and attackers have a chance to be calmed by their beauty. They may also use the Lover’s Kiss, a lesser power which fortifies endurance on self (25 points) and charms (15 points) for 30 seconds, but damages their fatigue (50 points).
- Mage - Those under the sign of the Mage have more magicka (+50) and mightier spells (10%). They can cast Mage's Brilliance to store their next spell to automatically cast on themselves when they enter combat and fortifying magicka (250 points), but at the cost of their willpower (2 points).
- Ritual - Those born under the Ritual are resilient to many ailments and masters of healing (+40% healing power). The Ritual's Prayer allows them to ward off evil curses and creatures, at the cost of their health (5/5s).
- Serpent - Those under the sign of the Serpent are more resistant to poison (50%) and inflict poison damage to foes who do not detect them. At will they may use the Serpent's Bite, paralyzing their target (3s) and absorbing all attributes (15 for 15s), but sacrificing endurance (2 points).
- Shadow - Those under the sign of the Shadow automatically channel their magicka (1/s) into a chameleon effect (35%) when sneaking. At will they may activate the Shadow’s Shroud, gaining invisibility (60s), but at the cost of damaged speed (2 points).
- Steed - Those under the sign of the Steed have more speed (+15) and have faster mounts. At will they can gain an incredible burst of speed and knock enemies down by running into them, but damaging their agility (2 points).
- Thief - Those under the Thief have a chance (10% of Luck) to critically hit with attacks and damaging spells, and the lesser power Thief’s Larceny, greatly enhancing their acrobatics and security and granting them a chance to avoid attacks, but at the cost of damaged luck (2 points).
- Tower - Those under the sign of the Tower reflect a portion of damage taken (15%). At will they may gain Tower's Vigilance, forcing enemies to attack them while gaining resistance to normal weapons (50%), night-eye, and detect life (15s), but becoming unable to move (5s).
- Warrior - Those under the Warrior have more strength (+10), become resistant to harm (50%) during power attacks and do more damage (+10) with them. At will they can enter the Warrior's Rage, restoring Fatigue (4/s) and fortifying Attack Damage (+10) for 30 seconds, but become exhausted after it ends.

## 2.0

**Added**
- Remastered Attributes
- Loot Menu
- Take or Equip
- Disable Detect Life During Dialog
- Magic Visuals Overhaul - Destruction particle fix
- Magic Visuals Overhaul - Fire Laser fix
- Progress Tracker - Even More Inis
- Arena Ascended - Retexture
- Ayleid Statues - Retextured
- Cultists Replace Conjurers
- Better Bound Items
- Elsweyr City Extension Voices
- Better Cities Resources - OCRAFT Integration
- Infinitum Compendium
- Star's Extended Dialogue - Roland Jenseric Voice Fix
- DLC Integration - Legacy Edition
- Horse HUD Bars - Standalone
- Companion Vilja - Non-Companion Voices
- The Blackwood Company
- Artifacts Reshoveled
- Archery Focus
- Knights of the Nine Revelation - Unvoiced Voices
- TES4Edit
- Reaction + voices addon
- Lore Dialogue 300 + voices addon
- Productive Mines
- Productive Mines - Vendors and Productive Mines - Vendors - OCRAFT
- Guild Advancement - Streamlined
- Oblivion Construction Set Extended
- Statues HD
- AV Uncapper
 - AV Uncapper Settings
- Modern Security Overhaul

**Updated**
- Maskar's Oblivion Overhaul
- Better Cities
- Kvatch Rebuilt
- OCRAFT Stations for Sale
- Crash Logger Improved
- OBSE
- Let People Speak
- AveSithis Engine Fixes

**Removed**
- Attribute Progression Redesign
- Dark Brotherhood Continued
- Curse of Hircine Resurrected
- Ivellon
- Goblin Minigames
- Guild Advancement
- Skill Diary Undone
- Wabbajack affects NPCs and Sheepstick mode
- Daedric Shrines Prodded with a Stick
- Collector Quests Revised
- Diverse Effect Icons
- Spell Renamer Basic
- The Drunken Dragon
- Unique Voices
- Explosives

**Bugfixes**
- ran Flora display fix through SNIFF which fixed several meshes that could cause crashes
- fixed prowler wolves sometimes having two pelts
- various clipping clutter disabled

**Changes**
- Sprinting is now 10% faster and consumes 2 less stamina per second
- Bound armors now carry an enchantment to fortify light and heavy armor by 15 points
- Skingrad Iron Mine will now drop the correct Iron Ingots used to craft with OCRAFT
- replaced some cape models from OOO and MOO with those from Traveling Equipment
- night brightness increased
- removed xp from crafting with Oblivion XP
- crates, sacks, and barrels in the starting ship will no longer have the stolen flag
- Oblivion XP is now disabled by default
