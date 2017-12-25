**User stats must first be requested and finish initializing before these commands can be used.**

### FindLeaderboard(name as string) as integer
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Sends a request to find the handle for a leaderboard.
<br>**Returns:**<br>
1 when sending the request to find the leaderboard succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->FindLeaderboard](https://partner.steamgames.com/doc/api/ISteamUserStats#FindLeaderboard)

### GetFindLeaderboardCallbackState() as integer
Returns the state of the FindLeaderboard callback.
<br>**Returns:**<br>
[A callback state.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

### GetLeaderboardHandle() as integer
Gets the handle to the leaderboard requested with FindLeaderboard.
<br>**Returns:**<br>
The leaderboard handle or 0 if finding the handle has failed.