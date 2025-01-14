https://github.com/tModLoader/tModLoader/wiki/Basic-tModLoader-Modding-Guide

# tModLoader API Documentation
The tModLoader API provides details about the classes and methods available for modding. Key references:

* Mod: The base class for creating a mod. It's generally used for defining global behaviors, content, and hooks.
* ModPlayer: A class for handling per-player state and logic, with hooks like PreUpdate.

https://docs.tmodloader.net/docs/stable/class_damage_class.html#ab1146bc8248cf1960ed4d53e96c4912f

## ModPlayer

* PreUpdate: This method runs before the player is updated, making it ideal for tracking NPC or game state before in-game changes occur.
* Postupdate: Processes after the hit
* OnHitNPC: Anything that hits an npc (enemy, boss, friendly npc, etc.)

These hooks are detailed in the ModPlayer documentation and the basic tModLoader modding guide.

https://docs.tmodloader.net/docs/stable/class_mod_player.html

## NPC Properties and Methods

* Main.npc: This array holds all the NPCs in the game.
* npc.active: A boolean property that indicates if an NPC is currently active in the world.
* npc.boss: A boolean property that identifies whether the NPC is a boss.
* These are well-documented in the tModLoader NPC section

# Player

Data that has to do with the individual player 

https://docs.tmodloader.net/docs/stable/class_player.html