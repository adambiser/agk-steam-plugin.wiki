In order to use a leaderboard, its handle must first be retrieved from the server.

# FindLeaderboard
**This command is asynchronous.**

Sends a request to find the handle for a leaderboard.
Check FindingLeaderboard and GetLeaderboardHandle to see when the handle has been found.

**Parameters**  
string: _name_ - The name of the leaderboard to find.

**Returns**  
int: 1 when sending the request to find the leaderboard succeeds; otherwise 0.

# FindingLeaderboard
Returns the state of the FindLeaderboard callback.
Once the callback finishes, check GetLeaderboardHandle to see whether it succeeded.

**Returns**  
int: 1 when FindLeaderboard has been called but the callback has not yet finished; otherwise 0.

# GetLeaderboardHandle
Gets the handle to the leaderboard requested with FindLeaderboard.

**Returns**  
int: The leaderboard handle or 0 if finding the handle has failed.