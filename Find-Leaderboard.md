**User stats must first be requested and finish initializing before these commands can be used.**

## FindLeaderboard
> FindLeaderboard(leaderboardName as string) as integer
> * _leaderboardName_ - The name of the leaderboard to find.  

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Sends a request to find the handle for a leaderboard.

**NOTE:** Currently only one leaderboard can be found at a time.  This will change in a later version.

**Returns:** 1 when sending the request to find the leaderboard succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->FindLeaderboard](https://partner.steamgames.com/doc/api/ISteamUserStats#FindLeaderboard)

## GetFindLeaderboardCallbackState
> GetFindLeaderboardCallbackState() as integer

Returns the state of the FindLeaderboard callback.

**Returns:** [A callback state.](Callbacks-and-Call-Results#states)

## GetLeaderboardHandle
> GetLeaderboardHandle() as integer

Gets the handle to the leaderboard requested with FindLeaderboard.

**Returns:** The leaderboard handle or 0 if finding the handle has failed.

