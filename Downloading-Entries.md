**In order to use a leaderboard, its handle must first be retrieved from the server.**

### DownloadLeaderboardEntries(handle as integer, [eLeaderboardDataRequest as integer](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDataRequest), nRangeStart as integer, nRangeEnd as integer) as integer

_[This command is initiates a call result.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#call-results)_

Downloads entries from a leaderboard.
While the Steam API allows any number of entries to be downloaded, this plugin has a limit of 10 entries.
<br>**Returns:**<br>
1 when the call succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->DownloadLeaderboardEntries](https://partner.steamgames.com/doc/api/ISteamUserStats#DownloadLeaderboardEntries)

### GetDownloadLeaderboardEntriesCallbackState() as integer
Returns the state of the DownloadLeaderboardEntries callback.
<br>**Returns:**<br>
[A callback state.](https://github.com/adambiser/agk-steam-plugin/wiki/Callbacks-and-Call-Results#states)

### GetDownloadedLeaderboardEntryCount() as integer
Gets the number of leaderboard entries returned by the DownloadLeaderboardEntries callback.  Limited to 10.
<br>**Returns:**<br>
The number of leaderboard entries returned.  0 when there are no entries.

### GetDownloadedLeaderboardEntryGlobalRank(index as integer) as integer
_This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0._

Gets a leaderboard entry's global rank.
<br>**Returns:**<br>
The entry's rank.

### GetDownloadedLeaderboardEntryScore(index as integer) as integer
_This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0._

Gets a leaderboard entry's score.
<br>**Returns:**<br>
The entry's score.

### GetDownloadedLeaderboardEntryUser(index as integer) as integer
**This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0.**

Gets a handle to the leaderboard entry's user SteamID.
<br>**Returns:**<br>
The entry's user SteamID handle.