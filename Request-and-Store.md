### RequestStats() as integer
**[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)**

Sends a request for user stats to Steam.

**This command is called within Init so AGK code will likely never need to call this command explicitly.**
<br>**Returns:**<br>
1 when sending the request succeeds; otherwise 0.  This is not an indication of whether user stats are initialized.  See StatsInitialized.
<br>**API Reference:**<br>
[ISteamUserStats->RequestUserStats](https://partner.steamgames.com/doc/api/ISteamUserStats#RequestUserStats)

### GetRequestStatsCallbackState() as integer
Returns the state of the RequestStats callback.
<br>**Returns:**<br>
[A callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

### StatsInitialized() as integer
Checks to see whether user stats have been initialized after a RequestStats call.
<br>**Returns:**<br>
integer: 1 when users stats are initialized; otherwise 0.

### StoreStats() as integer
**[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)**

Stores user stats online.
<br>**Returns:**<br>
1 when sending the request to store user stats succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->StoreStats](https://partner.steamgames.com/doc/api/ISteamUserStats#StoreStats)

### ResetAllStats(bAchievementsToo as integer) as integer
**[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)**

Resets user stats and optionally all achievements (when bAchievementsToo is 1).  This command also triggers the StoreStats callback.
<br>**Returns:**<br>
1 when sending the request to clear user stats succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->ResetAllStats](https://partner.steamgames.com/doc/api/ISteamUserStats#ResetAllStats)

### GetStoreStatsCallbackState() as integer
Returns the state of the StoreStats callback.
<br>**Returns:**<br>
[A callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

### StatsStored() as integer
Checks to see whether user stats have been stored online.
<br>**Returns:**<br>
1 when users stats have been stored online; otherwise 0.

### AchievementStored() as integer
Checks to see whether achievements have been stored online.
StatsStored will also indicate success when this happens.
<br>**Returns:**<br>
1 when achievements have been stored online; otherwise 0.