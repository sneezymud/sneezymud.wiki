# TODO list

## Project: BUGS and small features
Prioritize these first if they are important

* Crit EQ: This doesn't work as intended int hat it does nothing. The crit bonus on Aion's ego-trip buff does work so it shouldn't be hard to fix this
* Thief repair may use too many moves compared to other repairs
* Do advanced offense/defense have help files for all skills?
* Test armor affect on brawling skills. Looks like it's implemented so that better armor makes it easier to get spun/stomped etc
* ~add class to the (L)ist existing characters menu option~
* Better who command that shows class, level, race and title
* Is better att stat combat data possible?

## Project: General balance
How do we adjust the balance of things. Multiclass plays a big role here
* Special attacks should have a better hit chance vs auto attacks and give characters a chance to hit high level mobs with specials
* Nerf sanctuary. Down from 50% on self 18% on others to about 35% overall. Maybe clerics get a bonus (regardless of who casts it)
* Change all buffs to be consistent if cast on others. Make spellup simplified. This might be a nerf to some
* make buffs a bit less annoying to keep up
  * Maybe consolidate buffs - Armor, globe, shield could all give the same "affect" so you only need one.
  * higher level multi buff spells. Maybe armor and bless in one prayer, maybe for the whole group with one cast.

* Armor cap: there's a cap on armor that is super easy to hit. Probably need to reduce the overall affect of armor and allow greater amount to play a part
* Nerf Kwave. This is too effective. Should reduce the lockout amount and to the victim and increase the lockout amount to the caster.
* Possibly fix spell damage scaling. This might need to be tuned after we evaluate spell damage changes

## Project: Deikhan rework
Cleanup changes and improve usability based on feedback
* Add a newline to guardian's light helpfile
* Auras:
  * Message to room when starting or changing would be useful
  * Message on look (like armor, curse, sanc)
  * Improve help files for auras. Spells have a system so this may require some redo of the help command where that's implemented
  * Learn by doing
  * Add success check on pulse with a chance of failure
* Notification when smite expires
* immune to summon. Maybe this can be made to ignore the immunity for group members?

## Project: Balance Stats
Attempt to make the underused stats more impactful to the game.

* ~restore skill difficulty so that focus is used~
* ~Add int/wis damage modifier to spell casting~
* ~Update spell crits to increase overall criticism rate range and rely on wisdom~
* Agility: Make agi a bigger component of defense
  * possibly a universal (all beings) avoidance check (dodge) that is modified by Agility. Thieves can get a skill that increases it rather than be the only one with dodge
* ~Perception: Understanding languages~
* Wis/Int based way to make casting more efficient
  * lower spell cost or increase regen

## Project: Small Class improvements
Small changes that can make the class more useful. Giving myself an opportunity to improve the experience for players with less work than a large class rework. Also, new skills or changes to skills should play nice with multiclass.

* Mage:
  * Increase area damage
  * Add a short cast damage spell

* Warrior:
  * Add 2h spec for warriors
  * Add a decent/working damage skill
  * Rework block and give warriors a skill to improve the block chance

* Thief:
Thieves are in need of bigger rework sooner.
  * Make pierce crits suck less
  * Start adding dirty tricks (oh shit skills with cool downs that we brainstormed before). We can move them around later when we rework
  * Add an armor debuff skill

* Monk:
  * Make a few skills work with weapons to make them more multi class friendly (chain attack maybe)

* Cleric:
  * Rebalance afflictions: reduce cost on higher level afflictions so they are at least more efficient

* Shaman:
  * Improve Enliven to include small mana and piety regen

## Project: Procs
* Explore the possibility of additional item properties we can use to have quests (or in game mob procs etc) that improve items and procs
  * Turn in x to improve your item to the next tier and the proc will read the property of the item to know what to do.
* Rebalance all procs into tiers. In code label the tier
  * tier 1: basic damage
  * tier 2: damage plus a buff or debuff (non-game changing)
  * tier 3: Multiple affects, game changing buffs/debuffs
* Let's have a cool weapon proc for every class like the avenger stuff
  * Need an item to go with it
  * Need a quest to go with it (eew hard work)
* More non-weapon type procs. Like regeneration/piety regen
  * New buffs on tick
  * On hit (like shield procs)

## Project: Master disciplines
This is an idea for disciplines beyond advanced discs. They would require:
* completing basic discs
* at least one advanced disc
* possibly a quest
Each character could only learn one master disc ever
Do they need to be class specific?

Possibly psionic could be moved to a master disc. That's kind of the flavor I am going for. A cleric can be psionic but obviously it goes better with a mage. Some ideas:
* Chronomancer: time stop and travel spells for mage types
* Stalwart: Extreme tank type skills. rescue, control, damage mitigation and increased HPs
* Nature's cure: This could be a place to stick bearskin and create some regen type healing spells. Maybe piety, maybe mana based? Could be a way to give a healer some additional punch or create a char that can solo easier or fill in as a healer.
* Necromancer: Debuffs that heal, damage over time type spells and some ability to control/summon undead.

Of course all these ideas could be abilities we add to existing classes. With the current post-50 pracs and multiclass pracs there's not really a differentiation between chars. It would be nice to force people to make a choice about what their character is and how it develops.
This needs more brainstorming

## Project: New class!
Aion had an idea for a witcher type class. I think we need to think about what we need. It would be somewhat easy to add one additional class. Beyond that it would be hard.
My view of current classes:
* Tanks: Warrior/Deikhan
* Hitters: Monk/Thief
* Utility: Shaman/Mage
* Healing: Cleric

So it seems like we could use another healer but it's not like that job is hard or needs diversification. Druid seems like it could be a good fit to me. Healing spells that are more regen based, some damage spells, maybe pets. Existing ranger itemization makes sense.

What else are missing though?