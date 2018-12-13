**In order to use a leaderboard, its handle must first be retrieved from the server.**

## GetLeaderboardName
> GetLeaderboardName(hLeaderboard as integer) as string
> * _hLeaderboard_ - A leaderboard handle.  

Returns the leaderboard name.

**Returns:** The leaderboard name.

**API Reference:**: [ISteamUserStats->GetLeaderboardName](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardName)

## GetLeaderboardEntryCount
> GetLeaderboardEntryCount(hLeaderboard as integer) as integer
> * _hLeaderboard_ - A leaderboard handle.  

Returns the total number of entries in a leaderboard.

**Returns:** The number of entries in the leaderboard.

**API Reference:**: [ISteamUserStats->GetLeaderboardEntryCount](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardEntryCount)

## GetLeaderboardDisplayType
> GetLeaderboardDisplayType(hLeaderboard as integer) as integer
> * _hLeaderboard_ - A leaderboard handle.  

Returns the display type of a leaderboard.

**Returns:** An [ELeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardDisplayType) value.

**API Reference:**: [ISteamUserStats->GetLeaderboardDisplayType](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardDisplayType)

## GetLeaderboardSortMethod
> GetLeaderboardSortMethod(hLeaderboard as integer) as integer
> * _hLeaderboard_ - A leaderboard handle.  

Returns the sort order of a leaderboard.

**Returns:** An [ELeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#ELeaderboardSortMethod) value.

**API Reference:**: [ISteamUserStats->GetLeaderboardSortMethod](https://partner.steamgames.com/doc/api/ISteamUserStats#GetLeaderboardSortMethod)

