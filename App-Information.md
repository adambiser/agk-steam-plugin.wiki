## GetAppBuildID
> GetAppBuildID() as integer

Gets the buildid of this app, may change at any time based on backend updates to the game.

**Returns:** The App BuildID if installed; otherwise 0.

**API Reference:**: [ISteamApps->GetAppBuildId](https://partner.steamgames.com/doc/api/ISteamApps#GetAppBuildId)

## GetCurrentBetaName
> GetCurrentBetaName() as string

Checks if the user is running from a beta branch, and gets the name of the branch if they are.

**Returns:** The name of the beta branch running; otherwise an empty string if not a beta branch or the app is not installed

**API Reference:**: [ISteamApps->GetCurrentBetaName](https://partner.steamgames.com/doc/api/ISteamApps#GetCurrentBetaName)

## GetAvailableGameLanguages
> GetAvailableGameLanguages() as string

Gets a comma separated list of the languages the current app supports.

**Returns:** List of languages, separated by commas.

**API Reference:**: [ISteamApps->GetAvailableGameLanguages](https://partner.steamgames.com/doc/api/ISteamApps#GetAvailableGameLanguages)

## GetCurrentGameLanguage
> GetCurrentGameLanguage() as string

Gets the current language that the user has set.

**Returns:** The current language if the app is installed; otherwise an empty string.

**API Reference:**: [ISteamApps->GetCurrentGameLanguage](https://partner.steamgames.com/doc/api/ISteamApps#GetCurrentGameLanguage)

## IsAppInstalled
> IsAppInstalled(appID as integer) as integer
> * _appID_ - The App ID of the application to check.  

Checks if a specific app is installed.
This only works for base applications, not DLC. Use IsDLCInstalled for DLC instead.

**Returns:** 1 if the app is installed; otherwise 0.

**API Reference:**: [ISteamApps->BIsAppInstalled](https://partner.steamgames.com/doc/api/ISteamApps#BIsAppInstalled)

## GetAppInstallDir
> GetAppInstallDir(appID as integer) as string
> * _appID_ - The App ID to get the install dir for.  

Gets the install folder for a specific AppID.
This works even if the application is not installed, based on where the game would be installed with the default Steam library location.

**Returns:** The path the app is installed, or would be installed.

**API Reference:**: [ISteamApps->GetAppInstallDir](https://partner.steamgames.com/doc/api/ISteamApps#GetAppInstallDir)

## GetAppOwner
> GetAppOwner() as integer

Gets the Steam ID handle of the original owner of the current app. If it's different from the current user then it is borrowed.

**Returns:** A Steam ID handle.

**API Reference:**: [ISteamApps->GetAppOwner](https://partner.steamgames.com/doc/api/ISteamApps#GetAppOwner)

## GetEarliestPurchaseUnixTime
> GetEarliestPurchaseUnixTime(appID as integer) as integer
> * _appID_ - The App ID to get the purchase time for.  

Gets the time of purchase of the specified app in Unix epoch format (time since Jan 1st, 1970).

**Returns:** A Unix epoch time.

**API Reference:**: [ISteamApps->GetEarliestPurchaseUnixTime](https://partner.steamgames.com/doc/api/ISteamApps#GetEarliestPurchaseUnixTime)

## GetInstalledDepotsJSON
> GetInstalledDepotsJSON(appID as integer, maxDepots as integer) as string
> * _appID_ - The App to list the depots for.  
> * _maxDepots_ - The maximum number of depots to obtain.  

Gets a list of all installed depots for a given App ID in mount order.

**Returns:** A JSON string of an integer array.

## GetLaunchQueryParam
> GetLaunchQueryParam(key as string) as string
> * _key_ - The launch key to test for. Ex: param1  

Gets the associated launch parameter if the game is run via steam://run/<appid>/?param1=value1;param2=value2;param3=value3 etc.

**Returns:** The key value or an empty string if the key doesn't exist.

**API Reference:**: [ISteamApps->GetLaunchQueryParam](https://partner.steamgames.com/doc/api/ISteamApps#GetLaunchQueryParam)

## HasNewLaunchQueryParameters
> HasNewLaunchQueryParameters() as integer

Posted after the user executes a steam url with query parameters while running.
Once a post has been reported, this method returns 0 until another post arrives.

**Returns:** 1 when the user executes a steam url with query parameters while running; otherwise 0.

**API Reference:**: [ISteamApps->NewLaunchQueryParameters_t](https://partner.steamgames.com/doc/api/ISteamApps#NewLaunchQueryParameters_t)

## GetLaunchCommandLine
> GetLaunchCommandLine() as string

Gets the command line if game was launched via Steam URL, e.g. steam://run/<appid>//<command line>/.

**Returns:** The command line if launched via Steam URL.

**API Reference:**: [ISteamApps->GetLaunchCommandLine](https://partner.steamgames.com/doc/api/ISteamApps#GetLaunchCommandLine)

## IsCybercafe
> IsCybercafe() as integer

Checks whether the current App ID is for Cyber Cafes.

**Returns:** 1 if a cyber cafe; otherwise 0.

**API Reference:**: [ISteamApps->BIsCybercafe](https://partner.steamgames.com/doc/api/ISteamApps#BIsCybercafe)

## IsLowViolence
> IsLowViolence() as integer

Checks if the license owned by the user provides low violence depots.

**Returns:** 1 if the license owned by the user provides low violence depots; otherwise 0.

**API Reference:**: [ISteamApps->BIsLowViolence](https://partner.steamgames.com/doc/api/ISteamApps#BIsLowViolence)

## IsSubscribed
> IsSubscribed() as integer

Checks if the active user is subscribed to the current App ID.

**Returns:** 1 if the active user owns the current AppId; otherwise 0.

**API Reference:**: [ISteamApps->BIsSubscribed](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribed)

## IsSubscribedApp
> IsSubscribedApp(appID as integer) as integer
> * _appID_ - The App ID to check.  

Checks if the active user is subscribed to a specified AppId.
Only use this if you need to check ownership of another game related to yours, a demo for example.

**Returns:** 1 if the active user is subscribed to the specified App ID; otherwise 0.

**API Reference:**: [ISteamApps->BIsSubscribedApp](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedApp)

## IsSubscribedFromFamilySharing
> IsSubscribedFromFamilySharing() as integer

Check if user borrowed this game via Family Sharing, If true, call GetAppOwner() to get the lender SteamID

**Returns:** 1 if the active user borrowed this game via Family Sharing; otherwise 0.

**API Reference:**: [ISteamApps->BIsSubscribedFromFamilySharing](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedFromFamilySharing)

## IsSubscribedFromFreeWeekend
> IsSubscribedFromFreeWeekend() as integer

Checks if the user is subscribed to the current App ID through a free weekend.

**Returns:** 1 if the active user is subscribed to the current App Id via a free weekend; otherwise 0 for any other kind of license.

**API Reference:**: [ISteamApps->BIsSubscribedFromFreeWeekend](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedFromFreeWeekend)

## MarkContentCorrupt
> MarkContentCorrupt(missingFilesOnly as integer) as integer
> * _missingFilesOnly_ -   

Allows you to force verify game content on next launch.

If you detect the game is out-of-date (for example, by having the client detect a version mismatch with a server),
you can call use MarkContentCorrupt to force a verify, show a message to the user, and then quit.

**Returns:** A boolean as 0 or 1.  Steam API doesn't indicate what this means.

**API Reference:**: [ISteamApps->MarkContentCorrupt](https://partner.steamgames.com/doc/api/ISteamApps#MarkContentCorrupt)

