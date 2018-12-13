## LoggedOn
> LoggedOn() as integer

Checks to see whether the user is logged on to Steam.

**Returns:** 1 when the user is logged on; otherwise 0.

**API Reference:**: [ISteamUser->BLoggedOn](https://partner.steamgames.com/doc/api/ISteamUser#BLoggedOn)

## GetPersonaName
> GetPersonaName() as string

Gets the current users persona (display) name.

**Returns:** the name

**API Reference:**: [ISteamFriends->GetPersonaName](https://partner.steamgames.com/doc/api/ISteamFriends#GetPersonaName)

## GetSteamID
> GetSteamID() as integer

Gets a handle to the Steam ID of the account currently logged into the Steam client.

**Returns:** A SteamID handle

**API Reference:**: [ISteamUser->GetSteamID](https://partner.steamgames.com/doc/api/ISteamUser#GetSteamID)

## IsVACBanned
> IsVACBanned() as integer

Checks if the user has a VAC ban on their account.

**Returns:** 1 when the user has a VAC ban; otherwise 0.

**API Reference:**: [ISteamApps->BIsVACBanned](https://partner.steamgames.com/doc/api/ISteamApps#BIsVACBanned)

