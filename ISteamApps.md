

## GetDLCDataByIndexAppID
> GetDLCDataByIndexAppID(index as integer) as integer
> * _index_ - The index.  Should be between 0 and GetDLCCount() - 1.  

Returns the App ID of a DLC by index.

**Returns:** The AppID if the index is valid; otherwise 0.

**Reference:**  
[ISteamApps#GetDLCCount](https://partner.steamgames.com/doc/api/ISteamApps#GetDLCCount)  
[ISteamApps#BGetDLCDataByIndex](https://partner.steamgames.com/doc/api/ISteamApps#BGetDLCDataByIndex)

## GetDLCDataByIndexAvailable
> GetDLCDataByIndexAvailable(index as integer) as integer
> * _index_ - The index.  Should be between 0 and GetDLCCount() - 1.  

Returns whether the DLC at the given index is available.

**Returns:** 1 if available; otherwise 0.

**Reference:**  
[ISteamApps#GetDLCCount](https://partner.steamgames.com/doc/api/ISteamApps#GetDLCCount)  
[ISteamApps#BGetDLCDataByIndex](https://partner.steamgames.com/doc/api/ISteamApps#BGetDLCDataByIndex)

## GetDLCDataByIndexName
> GetDLCDataByIndexName(index as integer) as string
> * _index_ - The index.  Should be between 0 and GetDLCCount() - 1.  

Returns the name of the DLC at the given index.

**Returns:** The DLC name if the index is valid; otherwise and empty string.

**Reference:**  
[ISteamApps#GetDLCCount](https://partner.steamgames.com/doc/api/ISteamApps#GetDLCCount)  
[ISteamApps#BGetDLCDataByIndex](https://partner.steamgames.com/doc/api/ISteamApps#BGetDLCDataByIndex)

## IsAppInstalled
> IsAppInstalled(appID as integer) as integer
> * _appID_ - The App ID of the application to check.  

Checks if a specific app is installed.
This only works for base applications, not DLC. Use IsDLCInstalled for DLC instead.

**Returns:** 1 if the app is installed; otherwise 0.

**Reference:**  
[ISteamApps#BIsAppInstalled](https://partner.steamgames.com/doc/api/ISteamApps#BIsAppInstalled)

## IsCybercafe
> IsCybercafe() as integer

Checks whether the current App ID is for Cyber Cafes.

**Returns:** 1 if a cyber cafe; otherwise 0.

**Reference:**  
[ISteamApps#BIsCybercafe](https://partner.steamgames.com/doc/api/ISteamApps#BIsCybercafe)

## IsDLCInstalled
> IsDLCInstalled(appID as integer) as integer
> * _appID_ - The App ID of the DLC to check.  

Checks if the user owns a specific DLC and if the DLC is installed

**Returns:** 1 when the user owns a DLC and it is installed; otherwise 0.

**Reference:**  
[ISteamApps#BIsDlcInstalled](https://partner.steamgames.com/doc/api/ISteamApps#BIsDlcInstalled)

## IsLowViolence
> IsLowViolence() as integer

Checks if the license owned by the user provides low violence depots.

**Returns:** 1 if the license owned by the user provides low violence depots; otherwise 0.

**Reference:**  
[ISteamApps#BIsLowViolence](https://partner.steamgames.com/doc/api/ISteamApps#BIsLowViolence)

## IsSubscribed
> IsSubscribed() as integer

Checks if the active user is subscribed to the current App ID.

**Returns:** 1 if the active user owns the current AppId; otherwise 0.

**Reference:**  
[ISteamApps#BIsSubscribed](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribed)

## IsSubscribedApp
> IsSubscribedApp(appID as integer) as integer
> * _appID_ - The App ID to check.  

Checks if the active user is subscribed to a specified AppId.
Only use this if you need to check ownership of another game related to yours, a demo for example.

**Returns:** 1 if the active user is subscribed to the specified App ID; otherwise 0.

**Reference:**  
[ISteamApps#BIsSubscribedApp](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedApp)

## IsSubscribedFromFamilySharing
> IsSubscribedFromFamilySharing() as integer

Check if user borrowed this game via Family Sharing, If true, call GetAppOwner() to get the lender SteamID

**Returns:** 1 if the active user borrowed this game via Family Sharing; otherwise 0.

**Reference:**  
[ISteamApps#BIsSubscribedFromFamilySharing](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedFromFamilySharing)

## IsSubscribedFromFreeWeekend
> IsSubscribedFromFreeWeekend() as integer

Checks if the user is subscribed to the current App ID through a free weekend.

**Returns:** 1 if the active user is subscribed to the current App Id via a free weekend; otherwise 0 for any other kind of license.

**Reference:**  
[ISteamApps#BIsSubscribedFromFreeWeekend](https://partner.steamgames.com/doc/api/ISteamApps#BIsSubscribedFromFreeWeekend)

## IsVACBanned
> IsVACBanned() as integer

Checks if the user has a VAC ban on their account.

**Returns:** 1 when the user has a VAC ban; otherwise 0.

**Reference:**  
[ISteamApps#BIsVACBanned](https://partner.steamgames.com/doc/api/ISteamApps#BIsVACBanned)

## GetAppBuildID
> GetAppBuildID() as integer

Gets the buildid of this app, may change at any time based on backend updates to the game.

**Returns:** The App BuildID if installed; otherwise 0.

**Reference:**  
[ISteamApps#GetAppBuildId](https://partner.steamgames.com/doc/api/ISteamApps#GetAppBuildId)

## GetAppInstallDir
> GetAppInstallDir(appID as integer) as string
> * _appID_ - The App ID to get the install dir for.  

Gets the install folder for a specific AppID.
This works even if the application is not installed, based on where the game would be installed with the default Steam library location.

**Returns:** The path the app is installed, or would be installed.

**Reference:**  
[ISteamApps#GetAppInstallDir](https://partner.steamgames.com/doc/api/ISteamApps#GetAppInstallDir)

## GetAppOwner
> GetAppOwner() as integer

Gets the Steam ID handle of the original owner of the current app. If it's different from the current user then it is borrowed.

**Returns:** A Steam ID handle.

**Reference:**  
[ISteamApps#GetAppOwner](https://partner.steamgames.com/doc/api/ISteamApps#GetAppOwner)

## GetAvailableGameLanguages
> GetAvailableGameLanguages() as string

Gets a comma separated list of the languages the current app supports.

**Returns:** List of languages, separated by commas.

**Reference:**  
[ISteamApps#GetAvailableGameLanguages](https://partner.steamgames.com/doc/api/ISteamApps#GetAvailableGameLanguages)

## GetCurrentBetaName
> GetCurrentBetaName() as string

Checks if the user is running from a beta branch, and gets the name of the branch if they are.

**Returns:** The name of the beta branch running; otherwise an empty string if not a beta branch or the app is not installed

**Reference:**  
[ISteamApps#GetCurrentBetaName](https://partner.steamgames.com/doc/api/ISteamApps#GetCurrentBetaName)

## GetCurrentGameLanguage
> GetCurrentGameLanguage() as string

Gets the current language that the user has set.

**Returns:** The current language if the app is installed; otherwise an empty string.

**Reference:**  
[ISteamApps#GetCurrentGameLanguage](https://partner.steamgames.com/doc/api/ISteamApps#GetCurrentGameLanguage)

## GetDLCCount
> GetDLCCount() as integer

Gets the number of DLC pieces for the current app.

**Returns:** The number of DLC pieces for the current app.

**Reference:**  
[ISteamApps#GetDLCCount](https://partner.steamgames.com/doc/api/ISteamApps#GetDLCCount)

## GetDLCDownloadProgressBytesDownloaded
> GetDLCDownloadProgressBytesDownloaded(appID as integer) as integer
> * _appID_ - The App ID of the DLC to monitor.  

Gets the bytes downloaded of the download progress for DLC.

_Note: Steamworks returns an unsigned 64-bit integer, but AppGameKit only supports signed 32-bit integers.  Files larger than 2 GB will cause problems._

**Returns:** A JSON string of the download progress.

**Reference:**  
[ISteamApps#GetDlcDownloadProgress](https://partner.steamgames.com/doc/api/ISteamApps#GetDlcDownloadProgress)

## GetDLCDownloadProgressBytesTotal
> GetDLCDownloadProgressBytesTotal(appID as integer) as integer
> * _appID_ - The App ID of the DLC to monitor.  

Gets the bytes total of the download progress for DLC.

_Note: Steamworks returns an unsigned 64-bit integer, but AppGameKit only supports signed 32-bit integers.  Files larger than 2 GB will cause problems._

**Returns:** A JSON string of the download progress.

**Reference:**  
[ISteamApps#GetDlcDownloadProgress](https://partner.steamgames.com/doc/api/ISteamApps#GetDlcDownloadProgress)

## GetEarliestPurchaseUnixTime
> GetEarliestPurchaseUnixTime(appID as integer) as integer
> * _appID_ - The App ID to get the purchase time for.  

Gets the time of purchase of the specified app in Unix epoch format (time since Jan 1st, 1970).

**Returns:** A Unix epoch time.

**Reference:**  
[ISteamApps#GetEarliestPurchaseUnixTime](https://partner.steamgames.com/doc/api/ISteamApps#GetEarliestPurchaseUnixTime)

## GetFileDetails
> GetFileDetails(filename as string) as integer
> * _filename_ - The filename in the current depot.  

Asynchronously retrieves metadata details about a specific file in the depot manifest.

**Returns:** A[call result handle](Callbacks - and-Call - Results#call - results) on success; otherwise 0.

**Associated Methods:**  
[GetFileDetailsSHA1](ISteamApps#GetFileDetailsSHA1)  
[GetFileDetailsSize](ISteamApps#GetFileDetailsSize)

**Reference:**  
[ISteamApps#GetFileDetails](https://partner.steamgames.com/doc/api/ISteamApps#GetFileDetails)

## GetFileDetailsSHA1
> GetFileDetailsSHA1(hCallResult as integer) as string
> * _hCallResult_ - A GetFileDetails call result handle.  

Returns the SHA1 hash for the file.

_This method should only be used when the call result returned by [GetFileDetails](ISteamApps#GetFileDetails) has reported a GetCallResultCode of 1._

**Returns:** A 40 character hexidecimal string or an empty string if there was an error.

**Reference:**  
[ISteamApps#GetFileDetails](https://partner.steamgames.com/doc/api/ISteamApps#GetFileDetails)  
[ISteamApps#FileDetailsResult_t](https://partner.steamgames.com/doc/api/ISteamApps#FileDetailsResult_t)

## GetFileDetailsSize
> GetFileDetailsSize(hCallResult as integer) as integer
> * _hCallResult_ - A GetFileDetails call result handle.  

Returns the size of the file.

_This method should only be used when the call result returned by [GetFileDetails](ISteamApps#GetFileDetails) has reported a GetCallResultCode of 1._

**Returns:** The file size.

**Reference:**  
[ISteamApps#GetFileDetails](https://partner.steamgames.com/doc/api/ISteamApps#GetFileDetails)  
[ISteamApps#FileDetailsResult_t](https://partner.steamgames.com/doc/api/ISteamApps#FileDetailsResult_t)

## GetInstalledDepotsJSON
> GetInstalledDepotsJSON(appID as integer, maxDepots as integer) as string
> * _appID_ - The App to list the depots for.  
> * _maxDepots_ - The maximum number of depots to obtain.  

Gets a list of all installed depots for a given App ID in mount order.

**Returns:** A JSON string of an integer array.

**Reference:**  
[ISteamApps#GetInstalledDepots](https://partner.steamgames.com/doc/api/ISteamApps#GetInstalledDepots)

## GetLaunchCommandLine
> GetLaunchCommandLine() as string

Gets the command line if game was launched via Steam URL, e.g. steam://run/<appid>//<command line>/.

**Returns:** The command line if launched via Steam URL.

**Reference:**  
[ISteamApps#GetLaunchCommandLine](https://partner.steamgames.com/doc/api/ISteamApps#GetLaunchCommandLine)

## GetLaunchQueryParam
> GetLaunchQueryParam(key as string) as string
> * _key_ - The launch key to test for. Ex: param1  

Gets the associated launch parameter if the game is run via steam://run/<appid>/?param1=value1;param2=value2;param3=value3 etc.

**Returns:** The key value or an empty string if the key doesn't exist.

**Reference:**  
[ISteamApps#GetLaunchQueryParam](https://partner.steamgames.com/doc/api/ISteamApps#GetLaunchQueryParam)

## InstallDLC
> InstallDLC(appID as integer)
> * _appID_ - The App ID of the DLC you want to install.  

Install a DLC.  HasDLCInstalledResponse will report true when a DLC has finished installing.

**Reference:**  
[ISteamApps#InstallDLC](https://partner.steamgames.com/doc/api/ISteamApps#InstallDLC)

## MarkContentCorrupt
> MarkContentCorrupt(missingFilesOnly as integer) as integer
> * _missingFilesOnly_ - Only scan for missing files, don't verify the checksum of each file.  

Allows you to force verify game content on next launch.

If you detect the game is out-of-date (for example, by having the client detect a version mismatch with a server),
you can call use MarkContentCorrupt to force a verify, show a message to the user, and then quit.

**Returns:** A boolean as 0 or 1.  Steam API doesn't indicate what this means.

**Reference:**  
[ISteamApps#MarkContentCorrupt](https://partner.steamgames.com/doc/api/ISteamApps#MarkContentCorrupt)

## UninstallDLC
> UninstallDLC(appID as integer)
> * _appID_ - The App ID of the DLC you want to uninstall.  

Uninstall a DLC.

_Note: This appears to take place after exiting the app._

**Reference:**  
[ISteamApps#UninstallDLC](https://partner.steamgames.com/doc/api/ISteamApps#UninstallDLC)

## HasDLCInstalledResponse
> HasDLCInstalledResponse() as integer

Triggered after the current user gains ownership of DLC and that DLC is installed.

**Returns:** 1 when the callback has more responses to process; otherwise 0.

**Associated Methods:**  
[GetDLCInstalledAppID](ISteamApps#GetDLCInstalledAppID)

**Reference:**  
[ISteamApps#DlcInstalled_t](https://partner.steamgames.com/doc/api/ISteamApps#DlcInstalled_t)

## GetDLCInstalledAppID
> GetDLCInstalledAppID() as integer

Returns the App ID for the current LobbyGameCreated_t callback response.

_This method should only be used when HasDLCInstalledResponse has returned 1._

**Returns:** An App ID.

**Reference:**  
[ISteamApps#DlcInstalled_t](https://partner.steamgames.com/doc/api/ISteamApps#DlcInstalled_t)

## HasNewUrlLaunchParametersResponse
> HasNewUrlLaunchParametersResponse() as integer

Posted after the user executes a steam url with query parameters while running.
Once a post has been reported, this method returns 0 until another post arrives.

**Returns:** 1 when the user executes a steam url with query parameters while running; otherwise 0.

**Reference:**  
[ISteamApps#NewLaunchQueryParameters_t](https://partner.steamgames.com/doc/api/ISteamApps#NewLaunchQueryParameters_t)

