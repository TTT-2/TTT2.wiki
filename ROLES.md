ROLES is the main table of custom roles. You can easily access it by writing "ROLES".

The name/key of a custom roles table should be unique

# Parameters

````lua
color = Color()
````

The main colour of the custom role

***

````lua
dkcolor = Color()
````

The dark colour of the custom role

***

````lua
bgcolor = Color()
````

The background colour of the custom role

***

````lua
name = string
````

just a constant unique name for the script to determine. This will never change!

***

````lua
printName = string
````

The text that is printed to the player, e.g. in role alert

***

````lua
abbr = string
````

abbreviation

***

````lua
shop = bool
````

can the role access the [C] shop?

***

````lua
team = string 
````

the team name: roles with same team name are working together

You can use **TEAM_INNO**, **TEAM_TRAITOR** or any other string identifier

***

````lua
defaultEquipment = EQUIPMENT_TABLE
````

here you can set up your own default equipment

You can use **INNO_EQUIPMENT**, **TRAITOR_EQUIPMENT**, **SPECIAL_EQUIPMENT** or your own equipment table (containing string name of equipment)

***

````lua
visibleForTraitors = bool
````

other traitors can see this role / sync them with traitors / not necessary if the role is in TEAM_TRAITOR

***

````lua
surviveBonus = number
````

bonus multiplier for every survive while another player was killed

***

````lua
scoreKillsMultiplier = number 
````

the multiplier for the kill of player of another team

***

````lua
scoreTeamKillsMultiplier = number 
````

the multiplier for teamkilling (should be negative)

***

````lua
preventWin = bool
````

set true if role can't win (maybe because of own/special win conditions)

***

````lua
specialRoleFilter = bool
````

enables special role filtering hook: 'TTT2_SpecialRoleFilter'; be careful: this role will be excepted from receiving every role as innocent

***

````lua
radarColor = Color()
````

colour if someone is using the radar

***

````lua
showOnConfirm = bool
````

show role for every player on death

***

````lua
random = number [0-100]
````

defines the randomness of getting this role selecting in a round (should be between 1 and 99 to make sense).

Set the number to 0 (< 1) or 100 (> 99) to disable this feature for your role. Or just leave it blank ;)

***

````lua
notSelectable = bool
````

toggle whether a role can be selected or forced

***

````lua
networkRoles = ROLE_NAMES[TABLE]
````

The ROLE_NAMES should be a table that just contains roles that shall get synced with this custom role.

This is an easy way to do special networking/role-filtering without the "specialRoleFilter" method

BUT this should only be used in this way:

````lua
hook.Add("TTT2_FinishedSync", "CustomRInitT", function(first)
    if first then
        -- add a easy role filtering to receive all jesters
        -- but just do it, when the role was created, then update it with recommended function
        UpdateCustomRole("SERIALKILLER", {
            networkRoles = {
                ROLES["JESTER"]
            }
        })
    end
end)
````