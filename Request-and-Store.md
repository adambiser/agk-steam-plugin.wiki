# RequestStats
**This command is asynchronous.**

Sends a request for user stats to Steam.
Check RequestingStats and StatsInitialized to see when the user stats have been initialized.

This command is called within Init so AGK code will likely never need to call this command explicitly.

**Returns**  
int: 1 when sending the request succeeds; otherwise 0.  This is not an indication of whether user stats are initialized.  See StatsInitialized.

# RequestingStats
Returns the state of the RequestStats callback.  Once the callback finishes, check StatsInitialized to see whether it succeeded.

**Returns**  
int: 1 when RequestStats has been called but the callback has not yet finished; otherwise 0.

# StatsInitialized
Checks to see whether user stats have been initialized after a RequestStats call.

**Returns**  
int: 1 when users stats are initialized; otherwise 0.

# StoreStats
**This command is asynchronous.**

Stores user stats online.
Check StoringStats and StatsStored to see when user stats have been stored online.

**Returns**  
int: 1 when sending the request to store user stats succeeds; otherwise 0.

# ResetAllStats
**This command is asynchronous.**

Resets user stats and optionally all achievements.  This command also triggers the StoreStats callback.
Check StoringStats and StatsStored to see when user stats have been cleared online.

**Parameters**  
int: _bAchievementsToo_ - When set to 1, achievements are also cleared.

**Returns**  
int: 1 when sending the request to clear user stats succeeds; otherwise 0.

# StoringStats
Returns the state of the StoreStats callback.  Once the callback finishes, check StatsStored to see whether it succeeded.

**Returns**  
int: 1 when StoreStats or ResetAllStats has been called but the callback has not yet finished; otherwise 0.

# StatsStored
Checks to see whether user stats have been stored online.

**Returns**  
int: 1 when users stats have been stored online; otherwise 0.

# AchievementStored
Checks to see whether achievements have been stored online.
StatsStored will also indicate success when this happens.

**Returns**  
int: 1 when achievements have been stored online; otherwise 0.