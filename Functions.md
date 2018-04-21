There are new functions to easily handle the new custom roles.

# Functions

## Shared

### AddCustomRole(ROLE_NAME, ROLE_TABLE, CVARData_TABLE)
ROLE_NAME: the name of the custom role

ROLE_TABLE: the role data of the custom role (see [ROLES](https://github.com/Alf21/TTT2/wiki/ROLES))

CVARData_TABLE: the data for automatically create CVARs:

````lua
CVARData_TABLE = {
    pct = 0.13, -- necessary: percentage of getting this role selected (per player)
    maximum = 2, -- necessary: maximum amount of roles in a round
    minPlayers = 8, -- necessary: minimum amount of players until this role is able to get selected
    togglable = true, -- option to toggle a role for a client if possible (F1 menu)
    credits = 2 -- the starting credits of a specific role
}
````


This function should never be used/called just for SERVER or CLIENT (keep it outside)!
With the help of this method, you can add custom roles simply!

***

### UpdateCustomRole(ROLE_NAME, ROLE_TABLE)
ROLE_NAME: the name of the custom role

ROLE_TABLE: the new/updated role data of the custom role (see [ROLES](https://github.com/Alf21/TTT2/wiki/ROLES))

***

### Player:UpdateRole(ROLE_INDEX)

This function should be used INSTEAD of Player:SetRole(ROLE_INDEX)!

***

### Player:HasTeamRole(ROLE_TEAM): bool
RETURNS: bool

Check whether a player is in a special team

***

### Player:IsShopper(): bool
RETURNS: bool

Check whether a player can access the [C] shop

***

### Player:IsActiveShopper(): bool
RETURNS: bool

Check whether a player is active and can access the [C] shop

***

### SortRolesTable(Table)
Sort a table that just has ROLE_TABLEs inserted

***

### GetRoleByIndex(ROLE_INDEX): ROLE_TABLE
RETURNS: ROLE_TABLE

Get the ROLE_TABLE of a custom role with the help of the roles index

***

### GetRoleByName(ROLE_NAME): ROLE_TABLE
RETURNS: ROLE_TABLE

Get the ROLE_TABLE of a custom role with the help of the roles name

***

### GetRoleByAbbr(ROLE_ABBR)
RETURNS: ROLE_TABLE

Get the ROLE_TABLE of a custom role with the help of the roles name

***

### GetShopRoles(): Table[ROLE_TABLE]
RETURNS: Table[ROLE_TABLE] +++ a table of ROLE_TABLEs

Get each role that is able to access the [C] shop

***

### GetWinRoles(): Table[ROLE_TABLE]
RETURNS: Table[ROLE_TABLE] +++ a table of ROLE_TABLEs

Get each winning role (by default the first one of each team)

***

### GetTeamRoles(ROLE_TEAM): Table[ROLE_TABLE]
RETURNS: Table[ROLE_TABLE] +++ a table of ROLE_TABLEs

Get each role that is on the same team of ROLE_TEAM

***

### GetSortedRoles(): Table[ROLE_TABLE]
RETURNS: Table[ROLE_TABLE] +++ a table of ROLE_TABLEs

Get the sorted ROLES table

***

### table.Randomize(t)
Randomize a table

***

***

## Server

### Player:GetAvoidRole(ROLE_INDEX): bool
RETURNS: bool

Check if a player has disabled a special role (if possible)