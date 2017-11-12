**In order to use a leaderboard, its handle must first be retrieved from the server.**

# UploadLeaderboardScore
**[This command is asynchronous.](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks)**

Uploads a score to a leaderboard.

**Parameters**  
int: _handle_ - The handle of the leaderboard.  
int: _score_ - The score to upload.

**Returns**  
int: 1 if the request to upload the score succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->UploadLeaderboardScore](https://partner.steamgames.com/doc/api/ISteamUserStats#UploadLeaderboardScore)

# UploadLeaderboardScoreForceUpdate
**[This command is asynchronous.](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks)**

Uploads a score to a leaderboard.  Forces the server to accept the uploaded score.

**Parameters**  
int: _handle_ - The handle of the leaderboard.  
int: _score_ - The score to upload.

**Returns**  
int: 1 if the request to upload the score succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->UploadLeaderboardScore](https://partner.steamgames.com/doc/api/ISteamUserStats#UploadLeaderboardScore)

# GetFindLeaderboardCallbackState
Returns the state of the UploadLeaderboardScore callback.

**Returns**  
int: [a callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks#states)

# LeaderboardScoreStored
Gets whether the uploaded score was successfully received by the server leaderboard.

**Returns**  
int: 1 when successfully received; otherwise 0.

# LeaderboardScoreChanged
**This command should only be called when LeaderboardScoreStored returns 1.**

Gets whether the uploaded score caused the user's leaderboard entry to change or not.

**Returns**  
int: 1 if the score in the leaderboard changed.  0 if the existing score was better.

# GetLeaderboardUploadedScore
**This command should only be called when LeaderboardScoreStored returns 1.**

Gets the uploaded score returned by the UploadLeaderboardScore callback.

**Returns**  
int: The uploaded score that was attempted to set.

# GetLeaderboardGlobalRankNew
**This command should only be called when LeaderboardScoreStored returns 1.**

Gets the new global rank of the user in this leaderboard returned by the UploadLeaderboardScore callback

**Returns**  
int: The new global rank of the user in this leaderboard.

# GetLeaderboardGlobalRankPrevious
**This command should only be called when LeaderboardScoreStored returns 1.**

Gets the previous global rank of the user in this leaderboard returned by the UploadLeaderboardScore callback

**Returns**  
int: The previous global rank of the user in this leaderboard; 0 if the user had no existing entry.
