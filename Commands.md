## Commands and Arguments

A list of every available command and their accepted arguments in the Databaseable query system.

**NOTE: Most of these don't work**

___

### Commands

Command Name | Description | Basic Example | Detailed Information
--- | --- | --- | ---
`new` | Creates a new database if it doesn't exist | `new Scores(string name, int score, date achieved)` | N/A
`del` | Removes a preexisting database from the disk (also unloads if loaded) | `rem "scores.db"` | N/A
`load` | Loads a preexisting database into memory | `load Scores("scores.db")` | N/A
`unload` | Unloads an already loaded database from memory | `unload Scores` | N/A
`get` | Grabs information from a loaded database | `get Scores(score, achieved)` | N/A
`put` | Puts information into a loaded database | `put Scores("player1", 10000, "2016/13/5 14:23:17")` | N/A
`rem` | Removes rows from a loaded database | `rem Scores if(score > 20000)` | N/A
`check` | Returns whether a value exists in a loaded database | `check Scores` | N/A