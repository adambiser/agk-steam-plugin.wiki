**In order to use a leaderboard, its handle must first be retrieved from the server.**

### GetLeaderboardName(handle as integer) as string
Returns the leaderboard name.
<br>**Returns:**<br>
The leaderboard name.
<br>**API Reference:**<br>
[ISteamUserStats->GetLeaderboardName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardName)

### GetLeaderboardEntryCount(handle as integer) as integer
Returns the total number of entries in a leaderboard.
<br>**Returns:**<br>
The number of entries in the leaderboard.
<br>**API Reference:**<br>
[ISteamUserStats->GetLeaderboardEntryCount](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardEntryCount)

### GetLeaderboardDisplayType(handle as integer) as integer
Returns the display type of a leaderboard.
<br>**Returns:**<br>
An [ELeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDisplayType) value.
<br>**API Reference:**<br>
[ISteamUserStats->GetLeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardDisplayType)

### GetLeaderboardSortMethod(handle as integer) as integer
Returns the sort order of a leaderboard.
<br>**Returns:**<br>
An [ELeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardSortMethod) value.
<br>**API Reference:**<br>
[ISteamUserStats->GetLeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardSortMethod)