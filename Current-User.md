# LoggedOn
**Syntax:**<br>
LoggedOn() as integer
<br>**Description:**<br>
Checks to see whether the user is logged on to Steam.
<br>**Returns:**<br>
1 when the user is logged on; otherwise 0.
<br>**API Reference:**<br>
[ISteamUser->BLoggedOn](https://partner.steamgames.com/doc/api/ISteamUser#BLoggedOn)

# GetPersonaName
**Syntax:**<br>
GetPersonaName() as string
<br>**Description:**<br>
Gets the current users persona (display) name.
<br>**Returns:**<br>
the name
<br>**API Reference:**<br>
[ISteamFriends->GetPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetPersonaName)

# GetSteamID
**Syntax:**<br>
GetSteamID() as integer
<br>**Description:**<br>
Gets the Steam ID handle of the account currently logged into the Steam client.
<br>**Returns:**<br>
the SteamID handle
<br>**API Reference:**<br>
[ISteamUser->GetSteamID](https://partner.steamgames.com/doc/api/ISteamUser#GetSteamID)

# IsVACBanned
**Syntax:**<br>
IsVACBanned() as integer
<br>**Description:**<br>
Checks if the user has a VAC ban on their account.
<br>**Returns:**<br>
1 when the user is has a VAC ban; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->BIsVACBanned](https://partner.steamgames.com/doc/api/ISteamApps#BIsVACBanned)
