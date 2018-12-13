**User stats must first be requested and finish initializing before these commands can be used.**

## GetStatInt
> GetStatInt(name as string) as integer
> * _name_ - The 'API Name' of the stat.  

Gets the current value of an integer stat for the current user.
If the stat is not defined as an integer, an error will be raised.

**Returns:** The value of the stat.

**API Reference:**: [ISteamUserStats->GetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetStat)

## GetStatFloat
> GetStatFloat(name as string) as float
> * _name_ - The 'API Name' of the stat.  

Gets the current value of a float stat for the current user.
If the stat is not defined as a float, an error will be raised.

**Returns:** The value of the stat.

**API Reference:**: [ISteamUserStats->GetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#GetStat)

## SetStatInt
> SetStatInt(name as string, value as integer) as integer
> * _name_ - The 'API Name' of the stat.  
> * _value_ - The new value of the stat. This must be an absolute value, it will not increment or decrement for you.  

Sets the value of an integer stat for the current user.

**Returns:** 1 if setting the value succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->SetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#SetStat)

## SetStatFloat
> SetStatFloat(name as string, value as float) as integer
> * _name_ - The 'API Name' of the stat.  
> * _value_ - The new value of the stat. This must be an absolute value, it will not increment or decrement for you.  

Sets the value of a float stat for the current user.

**Returns:** 1 if setting the value succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->SetStat](https://partner.steamgames.com/doc/api/ISteamUserStats#SetStat)

## UpdateAvgRateStat
> UpdateAvgRateStat(name as string, countThisSession as float, sessionLength as float) as integer
> * _name_ - The 'API Name' of the stat.  
> * _countThisSession_ - The value accumulation since the last call to this function.  
> * _sessionLength_ - The amount of time in seconds since the last call to this function.  

Updates an AVGRATE stat with new values.  The value of these fields can be read with GetStatFloat.

**Returns:** 1 if setting the stat succeeds; otherwise 0.

**API Reference:**: [ISteamUserStats->UpdateAvgRateStat](https://partner.steamgames.com/doc/api/ISteamUserStats#UpdateAvgRateStat)

