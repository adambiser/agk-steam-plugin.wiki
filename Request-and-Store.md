## RequestStats
> RequestStats() as integer

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Sends a request for user stats to Steam.

_This command is called within Init so AGK code will likely never need to call this command explicitly._

**Returns:** 1 when sending the request succeeds; otherwise 0.  This is not an indication of whether user stats are initialized.  See StatsInitialized.

**API Reference:**: [ISteamUserStats->RequestUserStats](https://partner.steamgames.com/doc/api/ISteamUserStats#RequestUserStats)

## GetRequestStatsCallbackState
> GetRequestStatsCallbackState() as integer

Returns the state of the RequestStats callback.

**Returns:** [A callback state](Callbacks-and-Call-Results#states)

## StatsInitialized
> StatsInitialized() as integer

Checks to see whether user stats have been initialized after a RequestStats call.

**Returns:** 1 when users stats are initialized; otherwise 0.

## StoreStats
> StoreStats() as integer

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Stores user stats online.

**Returns:** 1 when sending the request to store user stats succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->StoreStats](https://partner.steamgames.com/doc/api/ISteamUserStats#StoreStats)

## ResetAllStats
> ResetAllStats(achievementsToo as integer) as integer
> * _achievementsToo_ - When 1 then achievements are also cleared.  

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Resets user stats and optionally all achievements (when bAchievementsToo is 1).  This command also triggers the StoreStats callback.

**Returns:** 1 when sending the request to clear user stats succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->ResetAllStats](https://partner.steamgames.com/doc/api/ISteamUserStats#ResetAllStats)

## GetStoreStatsCallbackState
> GetStoreStatsCallbackState() as integer

Returns the state of the StoreStats callback.

**Returns:** [A callback state.](Callbacks-and-Call-Results#states)

## StatsStored
> StatsStored() as integer

Checks to see whether user stats have been stored online.

**Returns:** 1 when users stats have been stored online; otherwise 0.

## AchievementStored
> AchievementStored() as integer

Checks to see whether achievements have been stored online.
StatsStored will also indicate success when this happens.

**Returns:** 1 when achievements have been stored online; otherwise 0.

