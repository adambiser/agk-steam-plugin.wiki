**In order to use a leaderboard, its handle must first be retrieved from the server.**

## DownloadLeaderboardEntries
> DownloadLeaderboardEntries(hLeaderboard as integer, [eLeaderboardDataRequest as integer](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDataRequest), rangeStart as integer, rangeEnd as integer) as integer
> * _hLeaderboard_ - A leaderboard handle.  
> * _eLeaderboardDataRequest_ - The type of data request to make.  
> * _rangeStart_ - The index to start downloading entries relative to eLeaderboardDataRequest.  
> * _rangeEnd_ - The last index to retrieve entries for relative to eLeaderboardDataRequest.  

_[This command is initiates a call result.](Callbacks-and-Call-Results#call-results)_

Downloads entries from a leaderboard.
While the Steam API allows any number of entries to be downloaded, this plugin has a limit of 10 entries.

**Returns:** 1 when the call succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->DownloadLeaderboardEntries](https://partner.steamgames.com/doc/api/ISteamUserStats#DownloadLeaderboardEntries), [ISteamUserStats->ELeaderboardDataRequest](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDataRequest)

## GetDownloadLeaderboardEntriesCallbackState
> GetDownloadLeaderboardEntriesCallbackState() as integer

Returns the state of the DownloadLeaderboardEntries callback.

**Returns:** [A callback state.](Callbacks-and-Call-Results#states)

## GetDownloadedLeaderboardEntryCount
> GetDownloadedLeaderboardEntryCount() as integer

Gets the number of leaderboard entries returned by the DownloadLeaderboardEntries callback.  Limited to 10.

**Returns:** The number of leaderboard entries returned.  0 when there are no entries.

**API Reference:**: [ISteamUserStats->LeaderboardScoresDownloaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoresDownloaded_t)

## GetDownloadedLeaderboardEntryGlobalRank
> GetDownloadedLeaderboardEntryGlobalRank(index as integer) as integer
> * _index_ - The index of the leaderboard entry.  

_This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0._

Gets a leaderboard entry's global rank.

**Returns:** The entry's rank.

**API Reference:**: [ISteamUserStats->LeaderboardScoresDownloaded_t](https://partner.steamgames.com/doc/api/ISteamUserStats#LeaderboardScoresDownloaded_t), [ISteamUserStats->GetDownloadedLeaderboardEntry](https://partner.steamgames.com/doc/api/ISteamUserStats#GetDownloadedLeaderboardEntry)

## GetDownloadedLeaderboardEntryScore
> GetDownloadedLeaderboardEntryScore(index as integer) as integer
> * _index_ - The index of the leaderboard entry.  

_This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0._

Gets a leaderboard entry's score.

**Returns:** The entry's score.

## GetDownloadedLeaderboardEntryUser
> GetDownloadedLeaderboardEntryUser(index as integer) as integer
> * _index_ - The index of the leaderboard entry.  

_This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0._

Gets a handle to the leaderboard entry's user SteamID.

**Returns:** The entry's user SteamID handle.

