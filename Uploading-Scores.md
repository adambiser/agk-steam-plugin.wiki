**In order to use a leaderboard, its handle must first be retrieved from the server.**

### UploadLeaderboardScore(handle as integer, score as integer) as integer
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Uploads a score to a leaderboard.
<br>**Returns:**<br>
1 if the request to upload the score succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->UploadLeaderboardScore](https://partner.steamgames.com/doc/api/ISteamUserStats#UploadLeaderboardScore)

### UploadLeaderboardScoreForceUpdate(handle as integer, score as integer) as integer
_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Uploads a score to a leaderboard.  Forces the server to accept the uploaded score.
<br>**Returns:**<br>
1 if the request to upload the score succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->UploadLeaderboardScore](https://partner.steamgames.com/doc/api/ISteamUserStats#UploadLeaderboardScore)

### GetUploadLeaderboardScoreCallbackState() as integer
Returns the state of the UploadLeaderboardScore callback.
<br>**Returns:**<br>
[A callback state.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

### LeaderboardScoreStored() as integer
Gets whether the uploaded score was successfully received by the server leaderboard.
<br>**Returns:**<br>
1 when successfully received; otherwise 0.

### LeaderboardScoreChanged() as integer
_This command should only be called when LeaderboardScoreStored returns 1._

Gets whether the uploaded score caused the user's leaderboard entry to change or not.
<br>**Returns:**<br>
1 if the score in the leaderboard changed.  0 if the existing score was better.

### GetLeaderboardUploadedScore() as integer
_This command should only be called when LeaderboardScoreStored returns 1._

Gets the uploaded score returned by the UploadLeaderboardScore callback.
<br>**Returns:**<br>
The uploaded score that was attempted to set.

### GetLeaderboardGlobalRankNew() as integer
_This command should only be called when LeaderboardScoreStored returns 1._

Gets the new global rank of the user in this leaderboard returned by the UploadLeaderboardScore callback
<br>**Returns:**<br>
The new global rank of the user in this leaderboard.

### GetLeaderboardGlobalRankPrevious() as integer
_This command should only be called when LeaderboardScoreStored returns 1._

Gets the previous global rank of the user in this leaderboard returned by the UploadLeaderboardScore callback
<br>**Returns:**<br>
The previous global rank of the user in this leaderboard; 0 if the user had no existing entry.
