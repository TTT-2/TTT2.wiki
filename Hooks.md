There are some custom hooks to improve the performance of TTT2 and make things possible.

# Hooks:

### TTT2_RoleInit() [SERVER]
This hook is called if the server is ready to receive new custom roles.
In an instance, custom roles are ONLY added to this hook (via/in AddCustomRole(ROLE_NAME, ROLE_TABLE, CVARData_TABLE) function)!

***

### TTT2_PreRoleInit() [SERVER]
This hook is called before TTT2_RoleInit()!

***

### TTT2_PostRoleInit() [SERVER]
This hook is called after TTT2_RoleInit()!

***

### TTT2_FinishedSync(Player: ply, bool: first) [SHARED]
Player: ply +++ the player that synced the classes
bool: first +++ This indicates whether it is the first initialization of the ROLES list for the clients (maybe useful for better performance or initializing new data)

This hook will be called if the server finished the sync of roles and the client have the updated roles list now.
Here you are able in the first instance to access the ROLES table with all the new custom roles.

***

### TTT2_SpecialRoleFilter(Entity: ply) [SERVER]
Entity: ply +++ This is the player that MAYBE shall receive the new role filtering (ply COULD BE NIL !)

This hook will be called if the server tries to do special role filtering in network messaging for a custom role. This will be enabled with the ROLES-parameter "specialRoleFilter"!

***

### TTT2_PreWinChecker(): WIN: win, ROLE: role [SERVER]
RETURNS:
WIN: win +++ The win condition. If a role should win, use WIN_ROLE
ROLE: role +++ The role that should win, ignore it if there is no WIN_ROLE 

This hook will be called before the server checks the win state. That means it is before the "TTTCheckForWin" hook.
Useful if you want to inject fast checks.

***

### TTT2_TellTraitors() [SERVER] [DEPRECATED]
This hook will be called if the server will tell the traitors about other traitors.

***

### TTT2_RoleTypeSet(PLAYER: ply) [SERVER]
PLAYER: ply ++ the player object

This hook will be called if the server has set the roles of each client. Useful if you want to add special equipment or something else!

***

### TTT2_GetIconRoleIndex [CLIENT]

Need to return nothing or ROLE_INDEX!

With this hook, you can change the icon of a dead player in the searching menu. Just return another ROLE_INDEX.
-- TODO more information

***

### TTT2_SearchRoleMaterialString [CLIENT]

Need to return nothing or ROLE_ABBR!

With this hook, you can change the icon of a dead player in the searching menu. Just return another ROLE_INDEX.
-- TODO more information

***

### TTT2_SearchBodyString(player) [SHARED]

Need to return nothing or ROLE_ABBR!

With this hook, you can change the icon of a dead player in the searching menu. Just return another ROLE_INDEX.
-- TODO more information

***

### TTT2_CanTransferToPlayer(target) [CLIENT]

Need to return nothing or bool!

With this hook, you can enable/disable whether a player is able to transfer credits to another player.

***

### TTT2_ScoringGettingRole(steamid) [SERVER]

Need to return nothing or ROLE_INDEX!

With this hook, you can modify the role that should be used to calculate the score.

***

### TTT2_SendFullStateUpdate [SERVER]

This hook is called on SendFullStateUpdate (to do custom networking).