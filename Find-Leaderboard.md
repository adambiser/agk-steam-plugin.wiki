**User stats must first be requested and finish initializing before these commands can be used.**

# FindLeaderboard
**Syntax:**<br>
FindLeaderboard(name as string) as integer
<br>**Description:**<br>
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Sends a request to find the handle for a leaderboard.
<br>**Returns:**<br>
1 when sending the request to find the leaderboard succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->FindLeaderboard](https://partner.steamgames.com/doc/api/ISteamUserStats#FindLeaderboard)

# GetFindLeaderboardCallbackState
**Syntax:**<br>
GetFindLeaderboardCallbackState() as integer
<br>**Description:**<br>
Returns the state of the FindLeaderboard callback.
<br>**Returns:**<br>
[A callback state.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

# GetLeaderboardHandle
**Syntax:**<br>
GetLeaderboardHandle() as integer
<br>**Description:**<br>
Gets the handle to the leaderboard requested with FindLeaderboard.
<br>**Returns:**<br>
The leaderboard handle or 0 if finding the handle has failed.