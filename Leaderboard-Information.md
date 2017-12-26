**In order to use a leaderboard, its handle must first be retrieved from the server.**

# GetLeaderboardName
**Syntax:**<br>
GetLeaderboardName(handle as integer) as string
<br>**Description:**<br>
Returns the leaderboard name.
<br>**Returns:**<br>
The leaderboard name.
<br>**API Reference:**<br>
[ISteamUserStats->GetLeaderboardName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardName)

# GetLeaderboardEntryCount
**Syntax:**<br>
GetLeaderboardEntryCount(handle as integer) as integer
<br>**Description:**<br>
Returns the total number of entries in a leaderboard.
<br>**Returns:**<br>
The number of entries in the leaderboard.
<br>**API Reference:**<br>
[ISteamUserStats->GetLeaderboardEntryCount](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardEntryCount)

# GetLeaderboardDisplayType
**Syntax:**<br>
GetLeaderboardDisplayType(handle as integer) as integer
<br>**Description:**<br>
Returns the display type of a leaderboard.
<br>**Returns:**<br>
An [ELeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDisplayType) value.
<br>**API Reference:**<br>
[ISteamUserStats->GetLeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardDisplayType)

# GetLeaderboardSortMethod
**Syntax:**<br>
GetLeaderboardSortMethod(handle as integer) as integer
<br>**Description:**<br>
Returns the sort order of a leaderboard.
<br>**Returns:**<br>
An [ELeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardSortMethod) value.
<br>**API Reference:**<br>
[ISteamUserStats->GetLeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardSortMethod)