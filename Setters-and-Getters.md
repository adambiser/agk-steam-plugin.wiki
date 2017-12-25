**User stats must first be requested and finish initializing before these commands can be used.**

### GetStatInt(name as string) as integer
Gets the current value of an integer stat for the current user.
If the stat is not defined as an integer, an error will be raised.
<br>**Returns:**<br>
The value of the stat.
<br>**API Reference:**<br>
[ISteamUserStats->GetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetStat)

### GetStatFloat(name as string) as float
Gets the current value of a float stat for the current user.
If the stat is not defined as a float, an error will be raised.
<br>**Returns:**<br>
The value of the stat.
<br>**API Reference:**<br>
[ISteamUserStats->GetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetStat)

### SetStatInt(name as string, value as integer) as integer
Sets the value of an integer stat for the current user.
<br>**Returns:**<br>
1 if setting the value succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->SetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#SetStat)

### SetStatFloat(name as string, value as float) as integer
Sets the value of a float stat for the current user.
<br>**Returns:**<br>
1 if setting the value succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->SetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#SetStat)

### UpdateAvgRateStat(name as string, countThisSession as float, sessionLength as float) as integer
Updates an AVGRATE stat with new values.  The value of these fields can be read with GetStatFloat.
<br>**Returns:**<br>
1 if setting the stat succeeds; otherwise 0.
<br>**API Reference:**<br>
[ISteamUserStats->UpdateAvgRateStat](https://partner.steamgames.com/doc/api/ISteamUserStats#UpdateAvgRateStat)