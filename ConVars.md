ConVars are made to dynamically change the settings of the server:
So you should add these ConVars (with modified names!) to your custom roles addon

# ConVars

````lua
CreateClientConVar("ttt_avoid_serialkiller", "0", true, true) [CLIENT]
````

should be "ttt_avoid_" + role_name.
This is an option for the clients to disable the role (if possible)
#### This will be automatically initialized by setting "togglable = true" in "AddCustomRole"

***

````lua
CreateConVar("ttt_serialkiller_pct", "0.13", FCVAR_NOTIFY) [SHARED]
````

should be "ttt_" .. name .. "_pct".
The percentage of being this special role
#### This will be automatically initialized by setting "pct = [number]" in "AddCustomRole"

***

````lua
CreateConVar("ttt_serialkiller_max", "1") [SHARED]
````

should be "ttt_" .. name .. "_max"
The maximum amount of players that can be this role
#### This will be automatically initialized by setting "maximum = [number]" in "AddCustomRole"

***

````lua
CreateConVar("ttt_serialkiller_min_players", "8") [SHARED]
````

should be "ttt_" .. name .. "_min_players"
The minimum amount of players until the role can be selected
#### This will be automatically initialized by setting "minPlayers = [number]" in "AddCustomRole"

***

````lua
CreateConVar("ttt_sk_credits_starting", "6") [SHARED]
````

should be "ttt_" .. abbr .. "_credits_starting".
This is just necessary if the custom role can access the [C] shop (toggled by the ROLES-parameter "shop")
#### This will be automatically initialized by setting "credits = [number]" in "AddCustomRole"

***

````lua
CreateConVar("ttt_serialkiller_enabled", "1") [SHARED]
````

should be "ttt_" .. name .. "_enabled".
This toggles the role (activate / deactivate)
#### This will be automatically initialized

***

````lua
CreateConVar("ttt_newroles_enabled", "1") [SHARED]
````

This toggles all custom roles (activate / deactivate)

***

````lua
CreateConVar("ttt_serialkiller_random", "20") [SHARED]
````

should be "ttt_" .. name .. "_enabled".
This sets the randomizer of getting this role in a round.
#### This will be automatically initialized