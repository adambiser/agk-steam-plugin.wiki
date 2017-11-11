In order to use a leaderboard, its handle must first be retrieved from the server.

# FindLeaderboard
**[This command is asynchronous.](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks)**

Sends a request to find the handle for a leaderboard.

**Parameters**  
string: _name_ - The name of the leaderboard to find.

**Returns**  
int: 1 when sending the request to find the leaderboard succeeds; otherwise 0.

# GetFindLeaderboardCallbackState
Returns the state of the FindLeaderboard callback.

**Returns**  
int: [a callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks#states)

# GetLeaderboardHandle
Gets the handle to the leaderboard requested with FindLeaderboard.

**Returns**  
int: The leaderboard handle or 0 if finding the handle has failed.