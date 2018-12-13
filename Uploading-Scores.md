**In order to use a leaderboard, its handle must first be retrieved from the server.**

## UploadLeaderboardScore
> UploadLeaderboardScore(hLeaderboard as integer, score as integer) as integer
> * _hLeaderboard_ - A leaderboard handle.  
> * _score_ - The score to upload.  

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Uploads a score to a leaderboard.  The leaderboard will keep the user's best score.

**Returns:** 1 if the request to upload the score succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->UploadLeaderboardScore](https://partner.steamgames.com/doc/api/ISteamUserStats#UploadLeaderboardScore), [ISteamUserStats->ELeaderboardUploadScoreMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardUploadScoreMethod)

## UploadLeaderboardScoreForceUpdate
> UploadLeaderboardScoreForceUpdate(hLeaderboard as integer, score as integer) as integer
> * _hLeaderboard_ - A leaderboard handle.  
> * _score_ - The score to upload.  

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Uploads a score to a leaderboard.  Forces the server to accept the uploaded score and replace any existing score.

**Returns:** 1 if the request to upload the score succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->UploadLeaderboardScore](https://partner.steamgames.com/doc/api/ISteamUserStats#UploadLeaderboardScore), [ISteamUserStats->ELeaderboardUploadScoreMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardUploadScoreMethod)

## GetUploadLeaderboardScoreCallbackState
> GetUploadLeaderboardScoreCallbackState() as integer

Returns the state of the UploadLeaderboardScore callback.

**Returns:** [A callback state.](Callbacks-and-Call-Results#states)

**API Reference:**: [ISteamUserStats->LeaderboardScoreUploaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoreUploaded_t)

## LeaderboardScoreStored
> LeaderboardScoreStored() as integer

Gets whether the uploaded score was successfully received by the server leaderboard.

**Returns:** 1 when successfully received; otherwise 0.

**API Reference:**: [ISteamUserStats->LeaderboardScoreUploaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoreUploaded_t)

## LeaderboardScoreChanged
> LeaderboardScoreChanged() as integer

_This command should only be called when LeaderboardScoreStored returns 1._

Gets whether the uploaded score caused the user's leaderboard entry to change or not.

**Returns:** 1 if the score in the leaderboard changed.  0 if the existing score was better.

**API Reference:**: [ISteamUserStats->LeaderboardScoreUploaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoreUploaded_t)

## GetLeaderboardUploadedScore
> GetLeaderboardUploadedScore() as integer

_This command should only be called when LeaderboardScoreStored returns 1._

Gets the uploaded score returned by the UploadLeaderboardScore callback.

**Returns:** The uploaded score that was attempted to set.

**API Reference:**: [ISteamUserStats->LeaderboardScoreUploaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoreUploaded_t)

## GetLeaderboardGlobalRankNew
> GetLeaderboardGlobalRankNew() as integer

_This command should only be called when LeaderboardScoreStored returns 1._

Gets the new global rank of the user in this leaderboard returned by the UploadLeaderboardScore callback

**Returns:** The new global rank of the user in this leaderboard.

**API Reference:**: [ISteamUserStats->LeaderboardScoreUploaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoreUploaded_t)

## GetLeaderboardGlobalRankPrevious
> GetLeaderboardGlobalRankPrevious() as integer

_This command should only be called when LeaderboardScoreStored returns 1._

Gets the previous global rank of the user in this leaderboard returned by the UploadLeaderboardScore callback

**Returns:** The previous global rank of the user in this leaderboard; 0 if the user had no existing entry.

**API Reference:**: [ISteamUserStats->LeaderboardScoreUploaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoreUploaded_t)

