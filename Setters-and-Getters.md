**User stats must first be requested and finish initializing before these commands can be used.**

# GetStatInt
Gets the current value of an integer stat for the current user.
If the stat is not defined as an integer, an error will be raised.

**Parameters**  
string: _name_ - The stat name within the API.

**Returns**  
int: The value of the stat.

**API Reference:** [ISteamUserStats->GetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetStat)

# GetStatFloat
Gets the current value of a float stat for the current user.
If the stat is not defined as a float, an error will be raised.

**Parameters**  
string: _name_ - The stat name within the API.

**Returns**  
float: The value of the stat.

**API Reference:** [ISteamUserStats->GetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetStat)

# SetStatInt
Sets the value of an integer stat for the current user.

**Parameters**  
string: _name_ - The stat name within the API.  
int: _data_ - The new value for the stat.

**Returns**  
int: 1 if setting the value succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->SetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#SetStat)

# SetStatFloat
Sets the value of a float stat for the current user.

**Parameters**  
string: _name_ - The stat name within the API.  
float: _data_ - The new value for the stat.

**Returns**  
int: 1 if setting the value succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->SetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#SetStat)

# UpdateAvgRateStat
Updates an AVGRATE stat with new values.  The value of these fields can be read with GetStatFloat.

**Parameters**  
string: _name_ - The stat name within the API.  
float: _countThisSession_ - The value accumulation since the last call to this function.  
float: _sessionLength_ - The amount of time in seconds since the last call to this function.

**Returns**  
int: 1 if setting the stat succeeds; otherwise 0.

**API Reference:** [ISteamUserStats->UpdateAvgRateStat](https://partner.steamgames.com/doc/api/ISteamUserStats#UpdateAvgRateStat)