Codenamed The Twisting Haunt based off of the RPG concept we had, this project seeks to create a combat system meant to be implemented into a larger game system, with a text-based RPG game being the primary target.

***

Current Goals:

-Documentation, especially with commonly used interfacing methods

-Implement an advanced client to play a short game using the combat project

    -Subtasks:
>
>   -Testing/Debugging
>
>   -Map implentation
>
>   -Usables can be used outside of combat
>
>   -Save/Load game functional
>
>   -Loading GameData from file to reduce DB connects and minimize loading time
>   
>   -Combat running through GUI
>   
>   -Triggers for combat upon room entry
>   
>   -GUI support for different hardware platforms


***
 
Future Iterations:

-Implement other subclasses of Entity ie. creature, undead, humaniod, etc

-Smarter AI:

    -Specific to entity type and based off intelligence to give players a greater challenge

    -Allow other entities to use items, equipment, spec. attacks, etc.

-Expanding Equipables to allow for dual-wielding, two-handed, and implementation of enitities with arms > 2

-Addition of character/entity artwork done in same style of GUI.

-Option menu to change GUI theme (colors, window sizes, etc.)

-Document store instead of relational model

-Enhanced descriptions for /commands

-/inspect triggers, e.g. "/inspect loose brick" to find Dusty Key or "/inspect chest" to launch combat with Chest Mimic

-Added commands, e.g. /open

-Modify stats based upon Equipables

-Battle mode that implements original Combat game

-Automatic "Time when last updated" field, with purpose of only loading new game data when patches have been applied

-Implementation of non-Combat and environmental objects, (e.g. "Wooden Door", "Skull", "Puddle", "Well")

-Blackbox testing with intended audiences

-Structure follows MVC architecture more closely

-Further division of game into organizational categories/packages
***

Completed Tasks:

-(Completed)Implement a battlesim where all entities are controlled by a player or players for testing the structure

-(Completed)Implement a basic client to test the classes

-(Completed)Implement consumable item objects to be used by entities capable of using them

-(Completed)Implement "special attack" objects to be contained in a list inside entity

-(Completed)Implement a "stupid" RNG ai to speed testing and enhance gameplay

-(Completed)Implement equipable item list for entities to enhance stats ie. armor, weapons

-(Completed)Implement an Player subclass of entity, implementing a unique PlayerADT

-(Completed)Implement a basic DB to store masterlists


***
