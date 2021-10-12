### Scripts you can manually call during play or utilize in a init script, etc.

This list will be expanded as time goes on.

### Run the Save Script
This script must be run in an scheduled environment. This will save the mission using PERSIST and update the save file for all players.

> **Arguments:**
> 
> 0: Whether to attempt to save old Slot Loadouts if a player is not present in that slot. `<BOOLEAN>`

***
> [[true],"RCOP\RCOPersist\RCOPsaving.sqf"] remoteExec ["execVM",0];
***
