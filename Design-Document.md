### Objective: 
Create a document that will ease the basic functions of battle in D&D for the DM, through initiative tracking, UI and tab delimited CSV files.

### Flow
User will create a tab delimited csv file that will contain all of the necessary information for the program.
 
Specifically (in order)
- Initiative 
- Human Player Name
- Character Name
- Armor Class (AC)
- Max Health (MHP)
- Current Health (CHP) 
- Condition.
 The program will read  the csv files in and create the appropriate windows.


### Turn Window (DM Only)
Shows the players in order in a list.
Each entry represents a combatant and the necessary immediate information required for the DM.

Commands (Right Click): 
- Add: Allows the DM to add a combatant.
- Remove: Allows the DM to remove a combatant.
- Condition:
   - Allows the DM to Add/Remove a condition from the character.
- More Info:
   - Shows more information about the selected combatant. 

### Turn Window (Players)
Shows the players in order in a list.
Each entry represents a combatant, and the necessary immediate information for players.

### Action Window
Roll Initiative - When this happens the DM will be able to enter in the initiatives for each of the players
Next Turn: Moves to the next character in the battle, and checks if any of the current character's condition exists
Import CSV: Imports a tab delimited csv file
