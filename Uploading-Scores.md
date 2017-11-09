# UploadLeaderboardScore
**This command is asynchronous.**

Uploads a score to a leaderboard.
Check UploadingLeaderboardScore and LeaderboardScoreStored to see when the score has been uploaded.

**Parameters**  
int: _handle_ - The handle of the leaderboard.
int: _score_ - The score to upload.

**Returns**  
int: 1 if the request to upload the score succeeds; otherwise 0.

# UploadingLeaderboardScore
Returns the state of the UploadLeaderboardScore callback. Once the callback finishes, check LeaderboardScoreStored to see whether it succeeded.

**Returns**  
int: 1 when UploadLeaderboardScore has been called but the callback has not yet finished; otherwise 0.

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
