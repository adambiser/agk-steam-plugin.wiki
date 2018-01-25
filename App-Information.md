# GetAppBuildID
**Syntax:**<br>
GetAppBuildID() as integer
<br>**Description:**<br>
Gets the buildid of this app, may change at any time based on backend updates to the game.
<br>**Returns:**<br>
The App BuildID if installed; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->GetAppBuildId](https://partner.steamgames.com/doc/api/ISteamApps#GetAppBuildId)

# GetCurrentBetaName
**Syntax:**<br>
GetCurrentBetaName() as string
<br>**Description:**<br>
Checks if the user is running from a beta branch, and gets the name of the branch if they are.
<br>**Returns:**<br>
The name of the beta branch running; otherwise an empty string if not a beta branch or the app is not installed
<br>**API Reference:**<br>
[ISteamApps->GetCurrentBetaName](https://partner.steamgames.com/doc/api/ISteamApps#GetCurrentBetaName)

# GetAvailableGameLanguages
**Syntax:**<br>
GetAvailableGameLanguages() as string
<br>**Description:**<br>
Gets a comma separated list of the languages the current app supports.
<br>**Returns:**<br>
List of languages, separated by commas.
<br>**API Reference:**<br>
[ISteamApps->GetAvailableGameLanguages](https://partner.steamgames.com/doc/api/ISteamApps#GetAvailableGameLanguages)

# GetCurrentGameLanguage
**Syntax:**<br>
GetCurrentGameLanguage() as string
<br>**Description:**<br>
Gets the current language that the user has set.
<br>**Returns:**<br>
The current language if the app is installed; otherwise an empty string.
<br>**API Reference:**<br>
[ISteamApps->GetCurrentGameLanguage](https://partner.steamgames.com/doc/api/ISteamApps#GetCurrentGameLanguage)

# IsAppInstalled
**Syntax:**<br>
IsAppInstalled(appID as integer) as integer
<br>**Description:**<br>
Checks if a specific app is installed.
This only works for base applications, not DLC. Use IsDLCInstalled for DLC instead.
<br>**Returns:**<br>
1 if the app is installed; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->BIsAppInstalled](https://partner.steamgames.com/doc/api/ISteamApps#BIsAppInstalled)

# GetAppInstallDir
**Syntax:**<br>
GetAppInstallDir(appID as integer) as string
<br>**Description:**<br>
Gets the install folder for a specific AppID.
This works even if the application is not installed, based on where the game would be installed with the default Steam library location.
<br>**Returns:**<br>
The path the app is installed, or would be installed.
<br>**API Reference:**<br>
[ISteamApps->GetAppInstallDir](https://partner.steamgames.com/doc/api/ISteamApps#GetAppInstallDir)

# GetAppOwner
**Syntax:**<br>
GetAppOwner() as integer
<br>**Description:**<br>
Gets the Steam ID of the original owner of the current app. If it's different from the current user then it is borrowed.
<br>**Returns:**<br>
A Steam ID handle.
<br>**API Reference:**<br>
[ISteamApps->GetAppOwner](https://partner.steamgames.com/doc/api/ISteamApps#GetAppOwner)

# GetEarliestPurchaseUnixTime
**Syntax:**<br>
GetEarliestPurchaseUnixTime(appID as integer) as integer
<br>**Description:**<br>
Gets the time of purchase of the specified app in Unix epoch format (time since Jan 1st, 1970).
<br>**Returns:**<br>
A Unix epoch time.
<br>**API Reference:**<br>
[ISteamApps->GetEarliestPurchaseUnixTime](https://partner.steamgames.com/doc/api/ISteamApps#GetEarliestPurchaseUnixTime)

# GetInstalledDepotsJSON
**Syntax:**<br>
GetInstalledDepotsJSON(appID as integer, maxDepots as integer) as string
<br>**Description:**<br>
Gets a list of all installed depots for a given App ID in mount order.
<br>**Returns:**<br>
A JSON string of an integer array.
<br>**API Reference:**<br>
[ISteamApps->GetInstalledDepots](https://partner.steamgames.com/doc/api/ISteamApps#GetInstalledDepots)

# GetLaunchQueryParam
**Syntax:**<br>
GetLaunchQueryParam(key as string) as string
<br>**Description:**<br>
Gets the associated launch parameter if the game is run via steam://run/<appid>/?param1=value1;param2=value2;param3=value3 etc.
<br>**Returns:**<br>
The key value or an empty string if the key doesn't exist.
<br>**API Reference:**<br>
[ISteamApps->GetLaunchQueryParam](https://partner.steamgames.com/doc/api/ISteamApps#GetLaunchQueryParam)

# HasNewLaunchQueryParameters
**Syntax:**<br>
HasNewLaunchQueryParameters() as integer
<br>**Description:**<br>
Posted after the user executes a steam url with query parameters while running.
Once a post has been reported, this method returns 0 until another post arrives.
<br>**Returns:**<br>
1 when the user executes a steam url with query parameters while running; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->NewLaunchQueryParameters_t](https://partner.steamgames.com/doc/api/ISteamApps#NewLaunchQueryParameters_t)

# IsCybercafe
**Syntax:**<br>
IsCybercafe() as integer
<br>**Description:**<br>
Checks whether the current App ID is for Cyber Cafes.
<br>**Returns:**<br>
1 if a cyber cafe; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->BIsCybercafe](https://partner.steamgames.com/doc/api/ISteamApps#BIsCybercafe)

# IsLowViolence
**Syntax:**<br>
IsLowViolence() as integer
<br>**Description:**<br>
Checks if the license owned by the user provides low violence depots.
<br>**Returns:**<br>
1 if the license owned by the user provides low violence depots; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->BIsLowViolence](https://partner.steamgames.com/doc/api/ISteamApps#BIsLowViolence)

# IsSubscribed
**Syntax:**<br>
IsSubscribed() as integer
<br>**Description:**<br>
Checks if the active user is subscribed to the current App ID.
<br>**Returns:**<br>
1 if the active user owns the current AppId; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->BIsSubscribed](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribed)

# IsSubscribedApp
**Syntax:**<br>
IsSubscribedApp(appID as integer) as integer
<br>**Description:**<br>
Checks if the active user is subscribed to a specified AppId.
Only use this if you need to check ownership of another game related to yours, a demo for example.
<br>**Returns:**<br>
1 if the active user is subscribed to the specified App ID; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->BIsSubscribedApp](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedApp)

# IsSubscribedFromFreeWeekend
**Syntax:**<br>
IsSubscribedFromFreeWeekend() as integer
<br>**Description:**<br>
Checks if the user is subscribed to the current App ID through a free weekend.
<br>**Returns:**<br>
1 if the active user is subscribed to the current App Id via a free weekend; otherwise 0 for any other kind of license.
<br>**API Reference:**<br>
[ISteamApps->BIsSubscribedFromFreeWeekend](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedFromFreeWeekend)

# MarkContentCorrupt
**Syntax:**<br>
MarkContentCorrupt(missingFilesOnly as integer) as integer
<br>**Description:**<br>
Allows you to force verify game content on next launch.
<br>**Returns:**<br>
A boolean as 0 or 1.  Steam API doesn't indicate what this means.
<br>**API Reference:**<br>
[ISteamApps->MarkContentCorrupt](https://partner.steamgames.com/doc/api/ISteamApps#MarkContentCorrupt)
