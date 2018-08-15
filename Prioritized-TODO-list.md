1. Link-dead CRASH BUG **(Highest Priority)**
<br><br>
2. Fix Reboot/Repop Treasures Issue **(High Priority)**
<br>--Commodities seem to accumulate on repop
<br>--Correct treasures to return to the reboot counter, currently bugged to follow the zone reset counter.
<br>--Ideally somehow create a timer that triggers this effect without a reboot, every 48 real hours.
<br><br>
3. Components **(Medium Priority)**
<br>--Components used to be objects with an individual cap on charges before they would create a second object. Example, you may have 10 cheetah paws which all have 7 charges each. Today they merge infinitely into one cheetah paw object.  
<br>--Desired fix: Globally set all components to have a cap of 100 charges when merging before creating a second object of the same type.
<br>--Change the protocol for 'sell all.comp' at shops to sell one OBJECT of each component type in player inventory rather than one CHARGE of each component type in inventory.
<br><br>
4. Builder Interface **(Medium Priority)**
<br>-- A clean up for the editing tools. Neatly stack interface in web client so that putty and other clients become unnecessary for building. 
<br><br> 
5. Timeout 4 Minutes **(Medium Priority)**
<br>--Ensure there is either an automatic solution or an option to keep connection alive via web client.
<br>--currently works fine for me in web client, but others have mentioned a problem. Already discussed putty, but hopefully a revised builder interface will make this a null issue.
<br><br>
6. Web Client **(Medium Priority)**
<br>--Change the trigger system to create a profile for each new character automatically which loads automatically when they log in with that character. Change the 'default' tab to 'global' which players can choose to select instead of their character name tab, rather than the other way around. Bookmark if there is no cleaner way.
<br>--Possibly add Hitpoints/Moves/Hunger/Thirst to a prompt bar. Perhaps a colored bar that scales up and down or simply has a percentage/number value in it. Whatever seems best to you, at your discretion.  
<br><br>
7. HP Scaling **(Medium Priority)**
<br>--In the old days, HP was gained on level. Now it is completely dependent upon Defense skill hones.
<br>--Quick fix, split this between the two so that it's roughly half and half of each.
<br>--Ideally, it would be nifty to have this be more tuned like a D&D system. IE: Mages/shaman gain 2hp per level, thief/monk/cleric gain 3hp, warrior/deik/ranger gain 4hp... and the rest of their total comes out of honing defense.
<br><br>
8. Make Thieves Great Again **(Low Priority)** >>If you have time for this...<<
<br>--Globally make backstabs/slits significantly easier to land on higher level mobs.
<br>--Change/remove code that decreases chance to land skills when the mob is already in combat.
<br>--Return to the ways of old, where being invisible/completely hidden/sneaky made a backstab/slit practically guaranteed to land if the mob doesn't have ts/di to counter it.
<br>--Give thieves a skill similar to Voplat for monks, so as to allow them to do damage vs non-magic resistances. Currently they can't use enhanced weapons, because those would glow and make it impossible to land sneaky skills. 
<br>--Give thieves a skill similar to the mage spell 'Faerie Fire' that reduces armor. Maybe call it 'Expose Weakness'. Set it as a timed debuff that is stackable with FF, though with reduced effect. 