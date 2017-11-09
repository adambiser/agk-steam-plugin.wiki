# DownloadLeaderboardEntries
**This command is asynchronous.**

Downloads entries from a leaderboard.
While the Steam API allows any number of entries to be downloaded, this plugin has a limit of 10 entries.

**Parameters**  
int: _handle_ - A leaderboard handle obtained from FindLeaderboard.  
int: _eLeaderboardDataRequest_ - The type of request to make.  See [ELeaderboardDataRequest values](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDataRequest).  
int: _nRangeStart_ - The index to start downloading entries relative to eLeaderboardDataRequest.  
int: _nRangeEnd_ - The last index to retrieve entries for relative to eLeaderboardDataRequest.  

**Returns**  
int: 1

# DownloadingLeaderboardEntries
Returns the state of the DownloadLeaderboardEntries callback. Once the callback finishes, check GetNumLeaderboardEntries to see whether it succeeded.

**Returns**  
int: 1 when DownloadLeaderboardEntries has been called but the callback has not yet finished; otherwise 0.

# GetNumLeaderboardEntries
Gets the number of leaderboard entries returned by the DownloadLeaderboardEntries callback.  Limited to 10.

**Returns**  
int: The number of leaderboard entries returned.  0 when there are no entries.

# GetLeaderboardEntryGlobalRank
**This command should only be used when GetNumLeaderboardEntries is greater than 0.**

Gets a leaderboard entry's global rank.

**Parameters**  
int: _index_ - The entry index, from 0 to GetNumLeaderboardEntries - 1.

**Returns**  
int: The entry's rank.

# GetLeaderboardEntryScore
**This command should only be used when GetNumLeaderboardEntries is greater than 0.**

Gets a leaderboard entry's score.

**Parameters**  
int: _index_ - The entry index, from 0 to GetNumLeaderboardEntries - 1.

**Returns**  
int: The entry's score.

# GetLeaderboardEntryPersonaName
**This command should only be used when GetNumLeaderboardEntries is greater than 0.**

Gets a leaderboard entry's user name.

**Parameters**  
int: _index_ - The entry index, from 0 to GetNumLeaderboardEntries - 1.

**Returns**  
string: The entry's Steam user name.