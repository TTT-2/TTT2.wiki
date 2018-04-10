There are new functions to easily handle the new custom roles.

# Functions

## Shared

### AddCustomRole(ROLE_TABLE): number (ROLE_INDEX)
RETURNS: number +++ This function returns the index of the inserted custom role

This function should only be used/called in the "TTT2_RoleInit" hook to prevent issues!
With the help of this method, you can add custom roles simply!

### Player:HasTeamRole(ROLE_TEAM): bool
RETURNS: bool

Check whether a player is in a special team

### Player:IsShopper(): bool
RETURNS: bool

Check whether a player can access the [C] shop

### Player:IsActiveShopper(): bool
RETURNS: bool

Check whether a player is active and can access the [C] shop

### SortRolesTable(Table)
Sort a table that just has ROLE_TABLEs inserted

### GetRoleByIndex(ROLE_INDEX): ROLE_TABLE
RETURNS: ROLE_TABLE

Get the ROLE_TABLE of a custom role with the help of the roles index

### GetRoleByName(ROLE_NAME): ROLE_TABLE
RETURNS: ROLE_TABLE

Get the ROLE_TABLE of a custom role with the help of the roles name

### GetShopRoles(): Table[ROLE_TABLE]
RETURNS: Table[ROLE_TABLE] +++ a table of ROLE_TABLEs

Get each role that is able to access the [C] shop

### GetWinRoles(): Table[ROLE_TABLE]
RETURNS: Table[ROLE_TABLE] +++ a table of ROLE_TABLEs

Get each winning role (by default the first one of each team)

### GetTeamRoles(ROLE_TEAM): Table[ROLE_TABLE]
RETURNS: Table[ROLE_TABLE] +++ a table of ROLE_TABLEs

Get each role that is on the same team of ROLE_TEAM

### GetSortedRoles(): Table[ROLE_TABLE]
RETURNS: Table[ROLE_TABLE] +++ a table of ROLE_TABLEs

Get the sorted ROLES table

### table.Randomize(t)
Randomize a table

***

## Server

### Player:GetAvoidRole(ROLE_INDEX): bool
RETURNS: bool

Check if a player has disabled a special role (if possible)