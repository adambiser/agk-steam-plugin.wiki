# IsDLCInstalled
**Syntax:**<br>
IsDLCInstalled(appID as integer) as integer
<br>**Description:**<br>
Checks if the user owns a specific DLC and if the DLC is installed
<br>**Returns:**<br>
1 when the user owns a DLC and it is installed; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->BIsDlcInstalled](https://partner.steamgames.com/doc/api/ISteamApps#BIsDlcInstalled)

# GetDLCDataJSON
**Syntax:**<br>
GetDLCDataJSON() as string
<br>**Description:**<br>
Gets DLC metadata of all DLCs for this app.
<br>**Returns:**<br>
A JSON string of an array of DLC information. (See steam_constants.agc)
```
Type DLCData_t
	AppID as integer	// If 0, the DLC is hidden.
	Available as integer	// Boolean: If 1, the user owns the DLC.
	Name as string
EndType
```

# GetDLCCount
**Syntax:**<br>
GetDLCCount() as integer
<br>**Description:**<br>
Gets the number of DLC pieces for the current app.
<br>**Returns:**<br>
The number of DLC pieces for the current app.
<br>**API Reference:**<br>
[ISteamApps->GetDLCCount](https://partner.steamgames.com/doc/api/ISteamApps#GetDLCCount)

# GetDLCDataByIndexJSON
**Syntax:**<br>
GetDLCDataByIndexJSON(index as integer) as string
<br>**Description:**<br>
Returns metadata for a DLC by index.
<br>**Returns:**<br>
A JSON string of the DLC information for the given index. (See steam_constants.agc)
```
Type DLCData_t
	AppID as integer	// If 0, the DLC is hidden.
	Available as integer	// Boolean: If 1, the user owns the DLC.
	Name as string
EndType
```
<br>**API Reference:**<br>
[ISteamApps->BGetDLCDataByIndex](https://partner.steamgames.com/doc/api/ISteamApps#BGetDLCDataByIndex)

# InstallDLC
**Syntax:**<br>
InstallDLC(appID as integer)
<br>**Description:**<br>
Installs a DLC.
HasNewDLCInstalled will report true when a DLC has finished installing.
<br>**API Reference:**<br>
[ISteamApps->InstallDLC](https://partner.steamgames.com/doc/api/ISteamApps#InstallDLC)

# UninstallDLC
**Syntax:**<br>
UninstallDLC(appID as integer)
<br>**Description:**<br>
Uninstall a DLC.

_Note: This appears to take place after exiting the app._
<br>**API Reference:**<br>
[ISteamApps->UninstallDLC](https://partner.steamgames.com/doc/api/ISteamApps#UninstallDLC)

# GetDLCDownloadProgressJSON
**Syntax:**<br>
GetDLCDownloadProgressJSON(appID as integer) as string
<br>**Description:**<br>
Gets the download progress for DLC.
<br>**Returns:**<br>
A JSON string of the download progress.
```
Type DownloadProgress_t
	AppID as integer			// If 0, the DLC is not currently downloading.
	BytesDownloaded as integer
	BytesTotal as integer
EndType
```
<br>**API Reference:**<br>
[ISteamApps->GetDlcDownloadProgress](https://partner.steamgames.com/doc/api/ISteamApps#GetDlcDownloadProgress)

# HasNewDLCInstalled
**Syntax:**<br>
HasNewDLCInstalled() as integer
<br>**Description:**<br>
Triggered after the current user gains ownership of DLC and that DLC is installed.
<br>**Returns:**<br>
1 when a DLC has finished installing; otherwise 0.
<br>**API Reference:**<br>
[ISteamApps->DlcInstalled_t](https://partner.steamgames.com/doc/api/ISteamApps#DlcInstalled_t)

# GetNewDLCInstalled
**Syntax:**<br>
GetNewDLCInstalled() as integer
<br>**Description:**<br>
HasNewDLCInstalled must be called prior to calling this function.

Gets the App ID of the newly installed DLC.
<br>**Returns:**<br>
An App ID.
<br>**API Reference:**<br>
[ISteamApps->DlcInstalled_t](https://partner.steamgames.com/doc/api/ISteamApps#DlcInstalled_t)
