### Objective: 
Create a document that will ease the basic functions of battle in D&D for the DM, through initiative tracking, UI and tab delimited CSV files.

### Flow
User will create a tab delimited csv file that will contain all of the necessary information for the program.The program will read the csv files in and create the appropriate windows.
 
Specifically (in order)
- Initiative 
- Human Player Name
- Character Name
- Armor Class (AC)
- Max Health (MHP)
- Current Health (CHP) 
- Condition.

### Windows
**Action Window (DM Only)**

Roll Initiative:
- When this happens the DM will be able to enter in the initiatives for each of the players

Next Turn:
- Moves to the next character in the battle, and checks if any of the current character's condition exists

Import CSV:
- Imports a tab delimited csv file

**Turn Window (Players)**
  - Lists all combatants and their respective, and necessary, information for players.

**Turn Window (DM Only)**
  - Lists all combatants and their respective information for the DM.

Right Click Commands: 
- Add: 
  - Add a combatant.
- Remove: 
  - Remove a combatant.
- Condition:
  - Opens new window where DM can Add/Remove a condition from the character.
- More Info:
  - Opens new window where DM Shows more information about the selected combatant. 

**Conditions Window (DM Only):**

Shows the current conditions that a combatant has. 

Right Click Commands: 
- Add: 
  - Add a combatant.
- Remove Checked: 
  - Removes all checked conditions for the combatant.

