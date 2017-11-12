# RequestStats
**[This command is asynchronous.](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks)**  
**API reference:**

Sends a request for user stats to Steam.

**This command is called within Init so AGK code will likely never need to call this command explicitly.**

**Returns**  
int: 1 when sending the request succeeds; otherwise 0.  This is not an indication of whether user stats are initialized.  See StatsInitialized.

**API Reference:** [ISteamUserStats->RequestUserStats](https://partner.steamgames.com/doc/api/ISteamUserStats#RequestUserStats)

# GetRequestStatsCallbackState
Returns the state of the RequestStats callback.

**Returns**  
int: [a callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks#states)

# StatsInitialized
Checks to see whether user stats have been initialized after a RequestStats call.

**Returns**  
int: 1 when users stats are initialized; otherwise 0.

# StoreStats
**[This command is asynchronous.](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks)**

Stores user stats online.

**Returns**  
int: 1 when sending the request to store user stats succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->StoreStats](https://partner.steamgames.com/doc/api/ISteamUserStats#StoreStats)

# ResetAllStats
**[This command is asynchronous.](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks)**

Resets user stats and optionally all achievements.  This command also triggers the StoreStats callback.

**Parameters**  
int: _bAchievementsToo_ - When set to 1, achievements are also cleared.

**Returns**  
int: 1 when sending the request to clear user stats succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->ResetAllStats](https://partner.steamgames.com/doc/api/ISteamUserStats#ResetAllStats)

# GetStoreStatsCallbackState
Returns the state of the StoreStats callback.

**Returns**  
int: [a callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks#states)

# StatsStored
Checks to see whether user stats have been stored online.

**Returns**  
int: 1 when users stats have been stored online; otherwise 0.

# AchievementStored
Checks to see whether achievements have been stored online.
StatsStored will also indicate success when this happens.

**Returns**  
int: 1 when achievements have been stored online; otherwise 0.