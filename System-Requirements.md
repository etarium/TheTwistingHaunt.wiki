<p>This page was copied verbatim from the original specification document utilized for the course project. At this time it has not been updated to reflect our current goals for the project. The Current Goals on the Wiki and Projects tab can provide a better vision. -Emily</p>
<h1>0.0 Game Overview</h1>
    <ol>
        <li>The program will verify a connection to a database. If the connection fails, the game will not open.</li>
        <li>The above mentioned database will be stored on a remote server, rather than dependent on local files and server configuration.</li>
        <li>The program will execute as a windowed application.</li>
        <li>The program will open and check for any available save files. If a save file exists, the option to load from a save file will be available.</li>
        <li>If there is no save file available, the only selection available will be a new game.</li>
        <li>Upon starting a new game, a character will be required to be created. Dependent on decisions made during creation, it will affect the character's base stats.</li>
        <li>The program will allow text input of strings. If the string is illegal given the listed commands, it will return a help document.</li>
        <li>Upon successful command, result text will display and continue the interactions. Successful in this case is defined as a string that is contained within the listed commands.</li>
        <li>Battle sequences may contain a unique list of acceptable commands. The above two points are still accurate within battle sequences.</li>
        <li>Objects will be pulled from the database to be interacted with. This may include NPCs, items, and other objects as needed.</li>
    </ol>
<h1>1.0 Winning The Game</h1>
    <ol>
        <li>You can't. You have lost the game.</li>
        <li>A player can win the game by successfully completing all quest objectives and reaching the end of the story. Verification of successful completion will occur in real time throughout the story as it is relevant for progression.</li>
        <li>The player will not be required to traverse the entirety of the map or interact with all objects.</li>
        <li>The required objects, travel, and interaction will be detailed within the player's active quest.</li>
    </ol>
<h1>2.0 Character Creation</h1>
    <ol>
        <li>The program will first verify whether or not a character has already been created.</li>
        <li>A player controlled character must be generated. This character may be generated with specifications determined by the program or by the user, as time permits.</li>
        <li>When the character is created, it should be determined to be a different entity than a NPC and thus treated differently by NPCs.</li>
        <li>The character will have a defined class, which will affect its base stats.</li>
        <li>The character should be capable of engaging in combat, collecting items, and navigating a map. These will be expanded upon further below.</li>
    </ol>
<h1>3.0 Navigation</h1>
    <ol>
        <li>A player will have a map that can be utilized at any time to determine location. The map will be generated using built in libraries.</li>
        <li>Character should be able to move North, South, East, and West. The map will reflect these changes as they are made. The direction moved will be verified with a database to verify character is within bounds.</li>
        <li>Followup: If character is out of bounds, a generic text displaying that they are at a part of the map that is unexplorable beyond this point.</li>
        <li>When the character moves to a new cell, data about the location will be pulled and the player will receive text about this new location.</li>
        <li>If a character reaches a cell with an encounter, the battle sequence will begin. The character will need to have a successful encounter to continue investigating the cell. (See below.)</li>
    </ol>
<h1>4.0 Encounters</h1>
    <ol>
        <li>Encounters will begin by reaching a cell that contains an aggressive NPC.</li>
        <li>Encounters will verify after each successful command whether HP has reached zero for the character or NPC. When one reaches zero, battle ends.</li>
        <li>Commands will be verified and be considered succesful if they are an acceptable string. If they are accepted further validation will occur.</li>
        <li>This validation includes ensuring that other parameters the action or object requires have been met. If they have not, the action will not complete and an appropriate message will display.</li>
        <li>If the command is not an acceptable string, a help document of available commands will display.</li>
        <li>A successful encounter is defined as the character having remaining HP while all aggressive NPCs have reached zero.</li>
        <li>After a successful encounter, other options within the cell become available.</li>
    </ol>
<h1>5.0 Interacting With Environment</h1>
    <ol>
        <li>Each new cell will contain a text description. These will generate based on location and quest objective.</li>
        <li>A character can interact with the environment using text based commands. These commands will be stored and can be accessed via a help document. The help document will also appear after an unsuccessful command.</li>
        <li>After successfully entering a command, appropriate text will appear to assist the player with completing a quest. The response may vary based on location and quest objective.</li>
        <li>The game will not display messages if objects within the cell are not interacted with. It is up to the player to be thorough in their examination of the cell.</li>
        <li>Commands within a cell will include talking, taking items, and examining surroundings. Based on the objects located within the cell, appropriate responses will be pulled.</li>
    </ol>
<h1>6.0 Interacting with NPCs</h1>
    <ol>
        <li>NPCs will be categorized as either aggressive or friendly. An aggressive NPC will trigger an encounter. A friendly NPC can be spoken to and can give/take items. This will be determined by a value.</li>
        <li>Friendly NPCs will typically be the source of quests or story progression. This will be validated against the database.</li>
        <li>Friendly NPCs will be created as time permits.</li>
    </ol>
<h1>7.0 Saving A Game</h1>
    <ol>
        <li>The player will have an option to save their game progress to return at a later time.</li>
        <li>The save file will be stored locally on the player's machine. It is not up to the client or database to retain save files.</li>
        <li>The option to save the game may be in real time or after completion of quest objectives.</li>
        <li>/SAVE will be one of the acceptable string commands.</li>
    </ol>