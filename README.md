----DISCLAIMERS \& CREDITS----



***DISCLAIMER: I AM NOT RESPONSIBLE FOR***

***CRASHES/CORRUPTIONS OF ANY SAVE FILES,***

***3DS CONSOLES, ETC. USE AT YOUR OWN RISK.***

***THIS APPLICATION HAS BEEN TESTED ON A***

***NEW 3DS XL WITH A POKEMON RUMBLE BLAST***

***CARTRIDGE. THE APPLICATION DOES NOT***

***CURRENTLY SUPPORT CITRA EMULATOR.***



**HUGE thanks to User154 on GBATemps for**

**discovering how save editing codes work!**

**Go check out the original stuff he put out here:**



**https://gbatemp.net/threads/editing-pokemon-in-rumble-blast-with-citra-and-squalr.661482/**



----INTRODUCTION----



Hi there!



If you're reading this, you've downloaded

the Pokémon Rumble Blast Editor v1.1.0.



This is an introduction \& how-to-use to

the Pokémon Rumble Blast Editor. It also

includes important warnings and quirks

I feel you should be aware of.



Firstly, lemme just cut to the chase.

Chances are that you're here because:



* You want a Pokémon you don't have
* You want moves that you wish your Pokémon had
* You want a trait on a Pokémon that it doesn't have
* You want certain traits on multi-trait traits (e.g. "Ultra", "Excellent", "Fabulous", "Epic", etc.)
* You want more +'s on a pre-existing trait that your Pokémon already has
* You want higher power level on a Pokémon (or lower, I won't judge) to deal more (or less) damage.
* You want more HP on a Pokémon (or lower, I still won't judge) to tank more (or less) hits.



...or some combination of these.



First of all, lemme break something to the

poor folks who want the latter 4 cases AND

THE STEPS THEY CAN TAKE TO STILL GET CLOSE

TO WHAT THEY WANT (Don't get discouraged yet

lol):



This application is only able to fully edit/change:

* Pokémon species
* Traits
* Moves



IT CANNOT FULLY EDIT:

* Power level
* HP
* The number of +'s on a trait
* The number or type of traits used in multi-trait traits

 	(e.g. "Ultra", "Excellent", "Fabulous", "Epic", etc.

 	Sorry, I know that's disappointing.)



NOW WAIT! BEFORE YOU LEAVE,

LISTEN TO WHAT I HAVE TO SAY:



In the case of power level, and HP, we

***can still sort of*** edit them, but the

usefulness of editing them varies.



Power level can be edited, ***but the***

***damage you deal will not change at all.***

If you replaced a Pokémon you recruited at

a *really* low World Star Rank, the attack

will be laughably poor, regardless of how

high you edited the power level. Sorry,

I just don't know how to influence that.

I'll keep it here in case someone (including

myself) ever figures out how to adjust it,

but I'll mark Power level as useless in the

app as long as it remains so.



HP editing, however, has a bit more practicality.

As long as the code you activate remains active,

you can always have the max HP level set to

whatever you like. However, just know that it will

be recalculated when it turns off.



There's some kind of anti-cheat system in

place that manually recalculates what your

Pokémon's power and HP ***should*** be and applies it

should you decide to edit these.



I personally noticed that, when you turn

off the cheat for HP, the max HP actually

gets recalculated in that instant or the

next loading zone, but the power gets

recalculated after you exit the

game (not sure why they're different).



If you're wondering how the recalculation works,

I have a rough understanding of it:



Power level is recalculated using three variables:

* The World Star Rank that the Pokémon

 	YOU REPLACED was recruited at

 	(Higher World Star Rank at the time

 	of recruitment = higher recalculated

 	power)

* The species of Pokémon it is (Legendary

 	Pokémon \& Fully evolved Pokémon = higher

 	recalculated power than lower evolutions)

* RNG that's associated with your Pokémon's

 	internal identifiers. I unfortunately have

 	no idea how to influence these. Just know

 	that sometimes it ends up being high and

 	some end up being low.



For example, I had two Blitzles I recruited outside

of Toy Town in 1-4 Challenger's Ground at power levels

109 (legacy power levels) on both. Both of them,

when changed to a Terrakion, yielded 152 and 153.

So yeah, that's what lead me to this understanding.



And no, the "Heroic" trait doesn't arbitrarily

raise the power, I tried to check. I tested using

Picky vs Heroic traits and Picky actually had a higher

recalculated power level (myth busted!). The game

probably has a special variable to influence the

power level for same species, same World Star Rank

Pokemon with/without the Heroic trait that hasn't

been discovered yet.



HP is recalculated using similar variables:



* The TRUE, recalculated power level of your

 	Pokémon based on the World Star Ranking

 	(higher power level/World Star Ranking =

 	higher recalculated HP).

* The species of Pokémon it is (Legendary

 	Pokémon \& Fully evolved Pokémon = higher

 	recalculated HP than lower evolutions)

* RNG that's associated with your Pokémon's

 	internal identifiers. I unfortunately have

 	no idea how to influence these. Just know

 	that sometimes it ends up being high and

 	some end up being low.

* The "Brawny" Trait! (Yes, Brawny does arbitrarily

 	raise the HP of a Pokemon that the game

 	actually does permanently remember after

 	saving!)



**So yeah, we can edit HP and Power level,**

**it just isn't permanent (unless you're the**

**"Brawny" trait). You need to constantly**

**reactivate the cheat every time.**



Now, in the case for the +'s on the traits:



This application cannot arbitrarily give/take

away +'s to traits, sorry, but it can't.



HOWEVER!



If the Pokemon you are replacing has a trait

with a +, then the new trait granted will also

have a +!



For instance, I had a "Perky+" Hydreigon that

I used code to replace for a Picky Arceus.

That Arceus became Picky+ Arceus!



Similarly, I did this with a "Brawny++"

Stoutland, which became a "Picky++" Arecus!



So in a way, it ***IS*** possible to determine

the number of +'s in a trait, but beware of

the World Star Rank at recruitment for the

Pokemon you're replacing! Epic++ doesn't matter

if your recalculated power level is 10!



Finally



This application generates hex codes that

are able to run on a modded 3DS using Luma

custom firmware (CFW). I haven't tried it

with an action replay, but you're welcome

to try.



Here's how it works:



\[Example Cheat Name Here]

69103724 00000000        ; (optional) safety check - always have this

5910374C 00000000        ; (optional) safety check - leave as-is for conditional write



; ---- Replace these X fields ----

09103724 0xSPECIES\_XXXXXXXX   ; species pointer (8 hex digits)  <-- replace SPECIES\_XXXXXXXX

09103728 0xMOVES\_BBBB\_AAAA    ; moves packed B first then A (8 hex digits) <-- replace MOVES\_BBBB\_AAAA

09103730 0xTRAIT\_XXXXXXXX     ; trait value (8 hex digits)  <-- replace TRAIT\_XXXXXXXX

09103744 0xPOWER\_XXXXXXXX     ; (optional) power (8 hex digits)  <-- replace POWER\_XXXXXXXX

09103740 0xHP\_CURR\_XXXXXXXX   ; (optional) current HP (8 hex digits)  <-- replace HP\_CURR\_XXXXXXXX

09103748 0xHP\_MAX\_XXXXXXXX    ; (optional) max HP (8 hex digits)  <-- replace HP\_MAX\_XXXXXXXX

; ---------------------------------



D2000000 00000000        ; end conditional block



***NOTE: For the full list of hex values of***

***moves, traits, or Pokémon, I recommend***

***you check out User154's GBAtemp page***

***that I linked above, where he posted them.***

***I want you to appreciate that he did that,***

***not me.***



Don't worry if you don't care to read

any of that, that's just nerd stuff.



----REQUIREMENTS----



**Prerequisites:**

* **Modded 3DS with Luma CFW (Sorry Citra users)**
* **SD card (for OG 3DS consoles)**
* **MicroSD card (for New 3DS consoles)**
* **Pokémon Rumble Blast (digital/cartridge)**



**Not Required but highly recommended:**

* **Powersaves or some form of**

&nbsp;	**game data save backups**



***NOTE: I recommend making a backup of your Pokémon***

***Rumble Blast save data before following***

***this guide, as this is more of a save editor***

***than it is a Pokémon generator.***





----USING POKEMON RUMBLE BLAST EDITOR----



Step 1: Open Pokemon\_Rumble\_Blast\_Editor\_v1.1.0.exe



Step 2: Select which partition your SD card is

&nbsp;	(Check your file explorer and find out

&nbsp;	which one your 3DS SD card is, mine was D:\\

&nbsp;	because it had all my files like DCIM, 3ds,

&nbsp;	Luma, etc.). Let it create a path to the

&nbsp;	cheats.txt if prompted.

&nbsp;	

***NOTE: The exact path you need to have your cheats***

***in is: "X:\\luma\\titles\\0004000000066C00\\cheats.txt",***

***where X:\\ is whatever partition your 3DS SD card is*** 

***(e.g., C:\\, D:\\, E:\\, etc.) THE APPLICATION WILL***

***MAKE IT FOR YOU IF YOU DIDN'T HAVE IT ALREADY,***

***SO HAVE NO FEAR! If you already had one in place*** 

***(for returning users), then the application will***

***find your old cheats.txt path and open up to your***

***cheats for live editing. The application, at the***

***bottom, should also say it's detected the cheats.txt***

***path and it should list out where it's working***

***so there's no ambiguity as to what it's reading.***



Step 3: Build your cheat:

















Step 4: Once finished, click "Add to Queue".

You should see it "Cheat Queue:", the name is
essentially just everything the cheat does.



Step 5: Repeat steps 3 \& 4 as needed. Use

the "Clear Queue" and "Remove Selected" buttons

as needed. 



Step 6: Once you have decided you're ready to 

export to the cheats.txt, select either "Add All"

or "Add Selected" (depending on what cheats you

want to put in right away).



Step 7: (Optional) Feel free to edit cheat

names however you like, just remember to 

click "Save Edits". Use the "Copy all to Clipboard",

"Reload from File" (use if you mix up manually

naming a cheat to reset to the old naming convention), 

and "Delete All" as needed.



Step 8: Close the application and safely 

eject your SD card and put it back into your 3DS.





----ACTIVATING CODES ON THE 3DS CONSOLE----



Step 1: Turn off your 3DS console.

Hold SELECT when powering on your system,

it should boot to the Luma3DS

configuration screen.



Step 2: Check off "Enable game patching"

It should look like this now:



"(x) Enable Game Patching"



Step 3: Press start on the Luma3DS

configuration menu to get to the

main menu.



Step 4: Open Pokémon Rumble Blast

(digital or cartridge, it should

not matter).



***NOTE: Don't enter any button***

***combinations during the 3DS splash***

***screen, I don't know what this will***

***do to your system or how it works on***

***other games, but just don't do it***

***here.***



***STEP 5: ARE YOU READING THIS?***

***MAKE SURE YOU ARE. READ AND UNDERSTAND***

***THE FOLLOWING BEFORE MOVING ON:***



Before you open any cheat menu,

know what you are about to do:



This is a save editor, not a

free Pokémon generator. Depending on

what cheat code you generated, you

will either replace the Pokémon

with another or have the same Pokémon

but with different moves, traits, power,

HP, etc.



The active Pokémon (i.e. the

Pokémon you just opened the game to

that is currently the one you are

piloting before swapping out anything)

is the Pokémon that will be subject

to the cheat codes. ***I HIGHLY RECOMMEND***

***HAVING YOUR ACTIVE POKEMON BEING ONE THAT***

***YOU'RE OKAY WITH CHANGING TO A DIFFERENT***

***POKEMON IF YOUR CHEATS INTEND TO CHANGE***

***OUT THE POKEMON TO A DIFFERENT SPECIES.***

***DON'T BLAME ME IF YOU'RE FAVORITE POKEMON***

***WAS CHANGED TO SOMETHING ELSE.***



But hey, you can also just change it back

using a save editing code if you remember

which Pokémon you accidentally transformed

it into.



Also, the cheats don't activate

the second you open the game or when you

take control of your Pokémon. **YOU TOGGLE**

when to activate them (more on that in a

second).



Swapping out by pressing X Pokémon

AND THEN activating the cheats WILL

NOT WORK. The only way the cheats

will work properly is:



1). Saving \& Quitting to the title

 	screen, then loading in and

 	activating the cheats again.

2). Going back to the home menu,

 	booting up the game again and

 	activating the cheats again.



Basically, pressing X at the start to

open the swap menu stops the cheats

from working.



***NOTE: Sometimes the act of saving or***

***exiting to the home menu results in a crash.***

***In my experience, this happens once in a***

***while, not due to any particular reason.***

***I have never seen it result in a save data***

***loss, but know that you have been warned***

***in case it does.***



Okay, so how do you activate your cheats

now that you have gotten past the title

screen and took control of your Pokémon

WITHOUT changing it yet?



**THE REAL STEP 5: If you hold**

**L + DPad down + SELECT while in**

**game, the Luma3DS mod menu should open.**



Step 6: Open "Cheats..." in the Luma3DS menu.



***WARNING: I DON'T RECOMMEND SELECTING MORE***

***THAN ONE CODE AT A TIME. I HAVE NEVER***

***TESTED IT, NOR DO I CARE TO.***



Step 7: Select ONE code of your choice to

use on your Pokémon.



Step 8: Press B two times to get back

to the game, exiting out of the Luma3DS menu.

You may notice your Pokémon may still look

the same.



Step 9: Press X to the swap Pokémon menu.

Did the codes work? If you changed the species

of Pokémon, is the menu reporting what you

wanted? To get the model to update on the field,

enter any loading zone, it should update.



If everything worked out, congrats! You

successfully used the save editor codes. Go nuts

on whatever you like.



Thanks for reading and have fun editing in

whatever makes your evil little heart desires.



-Ultramash

