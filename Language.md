In the next lines, you will find possible language strings that are needed to be defined to make your role works properly.

# Language
## General
If you want to add a language, you need to pay attention to the following syntax:

````lua
LANG.AddToLanguage([LANGUAGE_NAME], [KEYWORD], [TEXT])
````

* **LANGUAGE_NAME**: The name of the language. e.g. "English", "Deutsch", ...
* **KEYWORD**: The keyword that should be replaced. Available keywords are in the next section!
* **TEXT**: The text that shall replace the keyword

In addition to that, this should only be called for **CLIENT**s and on the **first** call of the "**TTT2_FinishedSync**" hook!

***

# Available keywords (with an included example of Clairvoyants role):

````lua
LANG.AddToLanguage("English", ROLES.CLAIRVOYANT.name, "Clairvoyant")
````

***

````lua
LANG.AddToLanguage("English", "hilite_win_" .. ROLES.CLAIRVOYANT.name, "THE CV WON") -- name of base role of a team -> maybe access with GetTeamRoles(ROLES.CLAIRVOYANT.team)[1].name
````

***

````lua
LANG.AddToLanguage("English", "win_" .. ROLES.CLAIRVOYANT.team, "The Clairvoyant has won!") -- team name
````

***

````lua
LANG.AddToLanguage("English", "info_popup_" .. ROLES.CLAIRVOYANT.name, 
    [[You are the Clairvoyant! 
    Play them all with your knowledge of each other!
    Do not talk too much about your ability, otherwise, you will quickly pay for it!]])
````

***
    
````lua
LANG.AddToLanguage("English", "body_found_" .. ROLES.CLAIRVOYANT.abbr, "This was a Clairvoyant...")
````

***

````lua
LANG.AddToLanguage("English", "search_role_" .. ROLES.CLAIRVOYANT.abbr, "This person was a Clairvoyant!")
````

***

````lua
LANG.AddToLanguage("English", "ev_win_" .. ROLES.CLAIRVOYANT.abbr, "The enlightened Clairvoyant won the round!")
````

***

````lua
LANG.AddToLanguage("English", "target_" .. ROLES.CLAIRVOYANT.name, "Clairvoyant!")
````

***

````lua
-- optional for toggling whether a player can avoid the role
LANG.AddToLanguage("English", "set_avoid_" .. ROLES.CLAIRVOYANT.abbr, "Avoid being selected as Clairvoyant!")
````

***

````lua
-- optional for toggling whether a player can avoid the role
LANG.AddToLanguage("English", "set_avoid_" .. ROLES.CLAIRVOYANT.abbr .. "_tip", 
    [[Enable this to ask the server not to select you as Clairvoyant if possible. Does not mean you are Traitor more often.]])
````