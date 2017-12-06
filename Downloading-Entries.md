**In order to use a leaderboard, its handle must first be retrieved from the server.**

# DownloadLeaderboardEntries
**[This command is asynchronous.](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks)**

Downloads entries from a leaderboard.
While the Steam API allows any number of entries to be downloaded, this plugin has a limit of 10 entries.

**Parameters**  
int: _handle_ - A leaderboard handle obtained from FindLeaderboard.  
int: _eLeaderboardDataRequest_ - The type of request to make.  See [ELeaderboardDataRequest values](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDataRequest).  
int: _nRangeStart_ - The index to start downloading entries relative to eLeaderboardDataRequest.  
int: _nRangeEnd_ - The last index to retrieve entries for relative to eLeaderboardDataRequest.  

**Returns**  
int: 1

**API Reference:** [ISteamUserStats->DownloadLeaderboardEntries](https://partner.steamgames.com/doc/api/ISteamUserStats#DownloadLeaderboardEntries)

# GetDownloadLeaderboardEntriesCallbackState
Returns the state of the DownloadLeaderboardEntries callback.

**Returns**  
int: [a callback state](https://github.com/adambiser/agk-steam-plugin/wiki/Asynchronous-Callbacks#states)

# GetDownloadedLeaderboardEntryCount
Gets the number of leaderboard entries returned by the DownloadLeaderboardEntries callback.  Limited to 10.

**Returns**  
int: The number of leaderboard entries returned.  0 when there are no entries.

# GetDownloadedLeaderboardEntryGlobalRank
**This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0.**

Gets a leaderboard entry's global rank.

**Parameters**  
int: _index_ - The entry index, from 0 to GetDownloadedLeaderboardEntryCount - 1.

**Returns**  
int: The entry's rank.

# GetDownloadedLeaderboardEntryScore
**This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0.**

Gets a leaderboard entry's score.

**Parameters**  
int: _index_ - The entry index, from 0 to GetDownloadedLeaderboardEntryCount - 1.

**Returns**  
int: The entry's score.

# GetDownloadedLeaderboardEntryPersonaName
**This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0.**

Gets a leaderboard entry's user name.

**Parameters**  
int: _index_ - The entry index, from 0 to GetDownloadedLeaderboardEntryCount - 1.

**Returns**  
string: The entry's Steam user name.

# GetDownloadedLeaderboardEntryAvatar
**This command should only be used when GetDownloadedLeaderboardEntryCount is greater than 0.**

Gets a leaderboard entry's avatar of the requested size.

[Read this for further information on handling avatars.](https://github.com/adambiser/agk-steam-plugin/wiki/Avatars)

**Parameters**  
int: _index_ - The entry index, from 0 to GetDownloadedLeaderboardEntryCount - 1.  
int: _size_ - [An avatar size.](https://github.com/adambiser/agk-steam-plugin/wiki/Avatars#avatar-sizes)

**Returns**  
int: [0 when no avatar is set, -1 when the avatar needs to download via callback, or an image handle.](https://github.com/adambiser/agk-steam-plugin/wiki/Avatars)

**API Reference:** [ISteamFriends->GetSmallFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetSmallFriendAvatar), [ISteamFriends->GetMediumFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetMediumFriendAvatar), [ISteamFriends->GetLargeFriendAvatar](https://partner.steamgames.com/doc/api/ISteamFriends#GetLargeFriendAvatar)