There are some custom hooks to improve the performance of TTT2 and make things possible.

# Hooks:

### TTT2_RoleInit()
This hook is called if the server is ready to receive new custom roles.
You should add custom roles ONLY in this hook (via AddCustomRole(ROLE) function)!

***

### TTT2_FinishedSync(bool: first)
bool: first +++ This indicates whether it is the first initialization of the ROLES list for the clients (maybe useful for better performance or initializing new data)

This hook is called if the server finished the sync of roles and the client have the updated roles list now.
Here you are able in the first instance to access the ROLES table with all the new custom roles.

***

### TTT2_SpecialRoleFilter(Entity: ply)
Entity: ply +++ This is the player that MAYBE shall receive the new role filtering (ply COULD BE NIL !)

This hook is called if the server tries to do special role filtering in network messaging for a custom role. This will be enabled with the ROLES-parameter "specialRoleFilter"!