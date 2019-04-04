

## IsBehindNAT
> IsBehindNAT() as integer

Checks if the current users looks like they are behind a NAT device.

**Returns:** 1 if the current user is behind a NAT, otherwise 0.

**Reference:**  
[ISteamUser#BIsBehindNAT](https://partner.steamgames.com/doc/api/ISteamUser#BIsBehindNAT)

## IsPhoneIdentifying
> IsPhoneIdentifying() as integer

Checks whether the user's phone number is used to uniquely identify them.

**Returns:** 1 f the current user's phone uniquely verifies their identity; otherwise, 0.

**Reference:**  
[ISteamUser#BIsPhoneIdentifying](https://partner.steamgames.com/doc/api/ISteamUser#BIsPhoneIdentifying)

## IsPhoneRequiringVerification
> IsPhoneRequiringVerification() as integer

Checks whether the current user's phone number is awaiting (re)verification.

**Returns:** 1 if the it is requiring verification; otherwise, 0.

**Reference:**  
[ISteamUser#BIsPhoneRequiringVerification](https://partner.steamgames.com/doc/api/ISteamUser#BIsPhoneRequiringVerification)

## IsPhoneVerified
> IsPhoneVerified() as integer

Checks whether the current user has verified their phone number.

**Returns:** 1 if the current user has phone verification enabled; otherwise, 0.

**Reference:**  
[ISteamUser#BIsTwoFactorEnabled](https://partner.steamgames.com/doc/api/ISteamUser#BIsTwoFactorEnabled)

## IsTwoFactorEnabled
> IsTwoFactorEnabled() as integer

Checks whether the current user has Steam Guard two factor authentication enabled on their account.

**Returns:** 1 if the current user has two factor authentication enabled; otherwise, 0.

**Reference:**  
[ISteamUser#IsPhoneVerified](https://partner.steamgames.com/doc/api/ISteamUser#IsPhoneVerified)

## LoggedOn
> LoggedOn() as integer

Checks to see whether the user is logged on to Steam.

**Returns:** 1 when the user is logged on; otherwise 0.

**Reference:**  
[ISteamUser#BLoggedOn](https://partner.steamgames.com/doc/api/ISteamUser#BLoggedOn)

## GetGameBadgeLevel
> GetGameBadgeLevel(series as integer, foil as integer) as integer
> * _series_ - If you only have one set of cards, the series will be 1.  
> * _foil_ - Check if they have received the foil badge.  

Gets the level of the users Steam badge for your game.
The user can have two different badges for a series; the regular badge (max level 5) and the foil badge (max level 1).

**Returns:** The user's badge level.

**Reference:**  
[ISteamUser#GetGameBadgeLevel](https://partner.steamgames.com/doc/api/ISteamUser#GetGameBadgeLevel)

## GetPlayerSteamLevel
> GetPlayerSteamLevel() as integer

Gets the Steam level of the user, as shown on their Steam community profile.

**Returns:** The level of the current user.

## GetSteamID
> GetSteamID() as integer

Gets a handle to the Steam ID of the account currently logged into the Steam client.

**Returns:** A SteamID handle

**Reference:**  
[ISteamUser#GetSteamID](https://partner.steamgames.com/doc/api/ISteamUser#GetSteamID)

## IsSteamIDValid
> IsSteamIDValid(hSteamID as integer) as integer
> * _hSteamID_ - The Steam ID handle to check.  

Checks to see if a Steam ID handle is valid.

**Returns:** 1 when the Steam ID handle is valid; otherwise 0.

## GetAccountID
> GetAccountID(hSteamIDUser as integer) as integer
> * _hSteamIDUser_ - A user Steam ID handle.  

Gets the the account ID (profile number) for the given Steam ID handle.

**Returns:** The account ID.

## GetSteamID3
> GetSteamID3(hSteamIDUser as integer) as string
> * _hSteamIDUser_ - A user Steam ID handle.  

Gets the the SteamID3 for the given Steam ID handle.

**Returns:** A string containing the SteamID3.

## GetSteamID64
> GetSteamID64(hSteamIDUser as integer) as string
> * _hSteamIDUser_ - A user Steam ID handle.  

Gets the the SteamID64 (profile number) for the given Steam ID handle.

**Returns:** A string containing the 64-bit SteamID64 in base 10.

## GetHandleFromSteamID64
> GetHandleFromSteamID64(steamID64 as string) as integer
> * _steamID64_ - A SteamID64 string.  

Returns the handle for the given SteamID64 string.

**Returns:** A Steam ID handle or 0.

