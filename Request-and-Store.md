# RequestStats
**Syntax:**<br>
RequestStats() as integer
<br>**Description:**<br>
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Sends a request for user stats to Steam.

_This command is called within Init so AGK code will likely never need to call this command explicitly._
<br>**Returns:**<br>
1 when sending the request succeeds; otherwise 0.  This is not an indication of whether user stats are initialized.  See StatsInitialized.
<br>**API Reference:**<br>
[ISteamUserStats->RequestUserStats](https://partner.steamgames.com/doc/api/ISteamUserStats#RequestUserStats)

# GetRequestStatsCallbackState
**Syntax:**<br>
GetRequestStatsCallbackState() as integer
<br>**Description:**<br>
Returns the state of the RequestStats callback.
<br>**Returns:**<br>
[A callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

# StatsInitialized
**Syntax:**<br>
StatsInitialized() as integer
<br>**Description:**<br>
Checks to see whether user stats have been initialized after a RequestStats call.
<br>**Returns:**<br>
integer: 1 when users stats are initialized; otherwise 0.

# StoreStats
**Syntax:**<br>
StoreStats() as integer
<br>**Description:**<br>
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Stores user stats online.
<br>**Returns:**<br>
1 when sending the request to store user stats succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->StoreStats](https://partner.steamgames.com/doc/api/ISteamUserStats#StoreStats)

# ResetAllStats
**Syntax:**<br>
ResetAllStats(bAchievementsToo as integer) as integer
<br>**Description:**<br>
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Resets user stats and optionally all achievements (when bAchievementsToo is 1).  This command also triggers the StoreStats callback.
<br>**Returns:**<br>
1 when sending the request to clear user stats succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->ResetAllStats](https://partner.steamgames.com/doc/api/ISteamUserStats#ResetAllStats)

# GetStoreStatsCallbackState
**Syntax:**<br>
GetStoreStatsCallbackState() as integer
<br>**Description:**<br>
Returns the state of the StoreStats callback.
<br>**Returns:**<br>
[A callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

# StatsStored
**Syntax:**<br>
StatsStored() as integer
<br>**Description:**<br>
Checks to see whether user stats have been stored online.
<br>**Returns:**<br>
1 when users stats have been stored online; otherwise 0.

# AchievementStored
**Syntax:**<br>
AchievementStored() as integer
<br>**Description:**<br>
Checks to see whether achievements have been stored online.
StatsStored will also indicate success when this happens.
<br>**Returns:**<br>
1 when achievements have been stored online; otherwise 0.