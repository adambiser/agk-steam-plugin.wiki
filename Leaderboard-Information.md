**In order to use a leaderboard, its handle must first be retrieved from the server.**

# GetLeaderboardName
Returns the leaderboard name.

**Parameters**  
int: _handle_ - A leaderboard handle obtained from FindLeaderboard.

**Returns**  
string: The leaderboard name.

**API Reference:** [ISteamUserStats->GetLeaderboardName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardName)

# GetLeaderboardEntryCount
Returns the total number of entries in a leaderboard.

**Parameters**  
int: _handle_ - A leaderboard handle obtained from FindLeaderboard.

**Returns**  
int: The number of entries in the leaderboard.

**API Reference:** [ISteamUserStats->GetLeaderboardEntryCount](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardEntryCount)

# GetLeaderboardDisplayType
Returns the display type of a leaderboard.

**Parameters**  
int: _handle_ - A leaderboard handle obtained from FindLeaderboard.

**Returns**  
int: The display type of a leaderboard. See [ELeaderboardDisplayType values](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDisplayType).

**API Reference:** [ISteamUserStats->GetLeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardDisplayType)

# GetLeaderboardSortMethod
Returns the sort order of a leaderboard.

**Parameters**  
int: _handle_ - A leaderboard handle obtained from FindLeaderboard.  

**Returns**  
int: The sort order of a leaderboard.  See [ELeaderboardSortMethod values](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardSortMethod).

**API Reference:** [ISteamUserStats->GetLeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardSortMethod)