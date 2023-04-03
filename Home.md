# WIKI : Card Game Creation Tool

Welcome to the Card Game Creation Tool Wiki!

## What is the Card Game Creation Tool? What can I make?

The Card Game Creation Tool is more of a base collection of scripts and objects meant to be able to quickly be used or expanded upon to create a functional card game. Art may be added, and scripts may be extended into inherited subclasses to build or alter original functionality, using CGCT as the foundation. At it's base lies the ability to create or add different effect types, actions, minions, and interactions. The basic layout between different setups follows the same formula, displayed in various scenes.

* One hand - One Field: This game-style is very similar to the game _Hearthstone_ Where each player has one hand and one field where they can place their summons on. 

* One hand - Multifield: Think of the card game _YuGiOh_ , where each player has one hand, and multiple fields to place their cards upon. 

* Multi-hand - Multifield: This type of game is possible with the CGCT base. For example, this game: (https://nerite-games.itch.io/jupiter-station-v-0-5) can be remade using the CGCT in order to improve upon the basic idea. (With the CGCT you can create multiple fields, extend the card class to have a designated valid field, and implement targeting using the basic "is it an enemy? --and/or-- is valid target category?" system in CGCT).

* One hand - Anyfield & Shared Fields: This is more akin to some card games where there may be a shared slot in the middle of the field (or anywhere designated as the shared field).  

You can also make games similar to Slay the Spire or Across the Obelisk, where your on-screen player character(s) is treated as a "summonable" and your player (which if enabled, is tied to your win/loss condition) and enemies function similarly. Your hands may only be filled with castables that affect you/your allies and your enemies. 

***

## What features does the CGCT currently have?

### Actions! 
Think of (do effect) to (target type) cards. With many defaults already implemented, and the ActionTargetPair type, all you need to do to add new actions, or targetable types, is to implement the new targeting to locate target(s) and verify the target for the targeting system. For actions, you can program in a new effect, or combine effects and name it as a new effect [for cases where you might want to name the combo instead of having both action types printed].

### Castables!
These are cards that do not get placed on the field, but may alter, damage, or otherwise affect the field in ways that don't require them to be placed. Think, spells, playable attacks, effect applicators.

### Summons!
These are placeable cards, like minions or monsters that go on the field. They typically have health and attack values (or can be extended to operate differently or add additional base stats to be displayed). They stick on the field and are typically targetable by other summons and castables.

### Energy Mechanics!
Although not all games have energy mechanics (some have per-turn card category limits), energy limits and card-playing requirements are in place and can be modified. Several basic types of energy regeneration or accumulation do come with CGCT. Do you gain more max energy each turn? Do you regen up to max or by an amount? Is there no regen at all? To define a new energy generation rule not included in the basic CGCT, you can simply expand upon the foundation.


***

## What's the End Goal of CGCT?

CGCT is mainly intended as a solo project to help me better understand the unity framework and systems within it that can be used to lay basic foundations that can be reused in many games. It's not perfect, nor is it the most complicated set of tools, but it's very flexible and modifiable since it exists as a set of scripts that can be freely modified and extended to meet the user's needs. It's a semester-long project that can maybe help some people get their simple games off the ground a bit easier. 

_A lot of the basic programming is there, so a lot of repetitive, motivation-killing early grind can be skipped, and you can see effects and make cards in your project almost immediately._

If this project continues longer than a semester, I intend to make it cleaner (both visually and code-wise) and maybe rebuild it to be more of an official tool instead of script based, to help appeal to the more programming-light hobbyists in card game dev.