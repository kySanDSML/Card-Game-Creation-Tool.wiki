# Design: How things Work

## Anatomy of the Base Card
The base card holds all your card info (as well as displays in words, what your card does/has). If you want to display/contain more information or change the layout of the card prefab, then you can simply create a new prefab card, add more display fields to the visual card, then extend the base card class types (ScriptableSummon, ScriptableCast) and CardSetup as necessary. Summoned cards will lose their energy cost display when summoned.

## Game Controller
The base of the "game" is the game controller. As this is not a "game" but a mechanic starter pack, the game controller is bare-bones, and functions as an example of how extant mechanics in the game can be controlled. It changes turns and holds basic states of the game that one would normally expect from a card game (Player X Win, Player X turn, Game Start, etc...). 

## Players
Players are a parent game object that ultimately holds all the player-specific game objects. As Player0 contains Player0's hand deck and hand, this would make it easier to extend the game to hide views of Player 0 from Player 1 (and vise versa) so they don't see each other's hand. But for now, this simply functions as a place to draw cards to and drag cards from.

## Fields

Fields are not under any player and are always visible to the player. Any card visibility that you may wish to add can be added to an extended summonable class. Player0 fields can only have Player0 cards placed upon it (and vise-versa). The fields check if the card is a valid type to be placed, and if the current fieldSlot is empty for a new summon.

## Summonable

Summonables are your run-of-the-mill "Monster" cards. These have health and attack by default and attacks-per-turn. A summonable can only attack as many times in a turn as they have attacks left. Summonables may also have modifiers added to them (purely visual for now with frame-work in place to add functionality) that might affect targeting, damage, onAttacked and onAttack actions or states. 

Summonables can have "targeting", "persistent", "on-turn (end/start)", "On Attack", "On Attacked", "On Summon" and "On Death" actions which proc when the conditions have been met. Currently, these are nonfunctional for time, but the empty framework is laid out in CGCT.

## Action Cards (Castables)

Castables are your "Spells" or Action Cards, simply put. These cards cannot be summoned, but are simply dragged out of the player hand to be played either on a whole field or a target. Castables that require a target to be cast, will not be cast unless a valid target is selected. Castables that don't (cards with no specific single target effect like "AOEs") will cast and do their effects on all found valid summons/target types.

## Targeting

Targeting is straightforward in CGCT. Simply drag and drop a card on whichever summonable you wish to target. In the case of a Summonable attack, this Summon will attack the enemy Summon, then all effects will proc.

Cards that only have "All_X" targets do not need to be targeted. 

# In the Code

## Summonable Keywords

Summonable Keywords are bolded terms that exist in many card games. These terms can be renamed using the Singleton Game Manager. Their variable names will remain the same in the code base but will display as different strings when printed to a card. This means you can rename common mechanics to fit your theme, or have long variable names that make it easier to find, that you might not want the player to see like "setSelfPrimaryTarget" and 'Instigate'.