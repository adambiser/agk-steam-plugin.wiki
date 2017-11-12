**User stats must first be requested and finish initializing before these commands can be used.**

# FindLeaderboard
**[This command is asynchronous.](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks)**

Sends a request to find the handle for a leaderboard.

**Parameters**  
string: _name_ - The name of the leaderboard to find.

**Returns**  
int: 1 when sending the request to find the leaderboard succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->FindLeaderboard](https://partner.steamgames.com/doc/api/ISteamUserStats#FindLeaderboard)

# GetFindLeaderboardCallbackState
Returns the state of the FindLeaderboard callback.

**Returns**  
int: [a callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks#states)

# GetLeaderboardHandle
Gets the handle to the leaderboard requested with FindLeaderboard.

**Returns**  
int: The leaderboard handle or 0 if finding the handle has failed.