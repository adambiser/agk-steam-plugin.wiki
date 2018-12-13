## IsDLCInstalled
> IsDLCInstalled(appID as integer) as integer
> * _appID_ - The App ID of the DLC to check.  

Checks if the user owns a specific DLC and if the DLC is installed

**Returns:** 1 when the user owns a DLC and it is installed; otherwise 0.

**API Reference:**: [ISteamApps->BIsDlcInstalled](https://partner.steamgames.com/doc/api/ISteamApps#BIsDlcInstalled)

## GetDLCDataJSON
> GetDLCDataJSON() as string

Gets DLC metadata of all DLCs for this app.

**Returns:** A JSON string of an array of DLC information. (See steam_constants.agc)
```
Type DLCData_t
	AppID as integer	// If 0, the DLC is hidden.
	Available as integer	// Boolean: If 1, the user owns the DLC.
	Name as string
EndType
```

**API Reference:**: [ISteamApps->GetDLCCount](https://partner.steamgames.com/doc/api/ISteamApps#GetDLCCount), [ISteamApps->BGetDLCDataByIndex](https://partner.steamgames.com/doc/api/ISteamApps#BGetDLCDataByIndex)

## GetDLCCount
> GetDLCCount() as integer

Gets the number of DLC pieces for the current app.

**Returns:** The number of DLC pieces for the current app.

**API Reference:**: [ISteamApps->GetDLCCount](https://partner.steamgames.com/doc/api/ISteamApps#GetDLCCount)

## GetDLCDataByIndexJSON
> GetDLCDataByIndexJSON(index as integer) as string
> * _index_ - Index of the DLC to get between 0 and GetDLCCount.  

Returns metadata for a DLC by index.

**Returns:** A JSON string of the DLC information for the given index. (See steam_constants.agc)
```
Type DLCData_t
	AppID as integer	// If 0, the DLC is hidden.
	Available as integer	// Boolean: If 1, the user owns the DLC.
	Name as string
EndType
```

**API Reference:**: [ISteamApps->BGetDLCDataByIndex](https://partner.steamgames.com/doc/api/ISteamApps#BGetDLCDataByIndex)

## InstallDLC
> InstallDLC(appID as integer)
> * _appID_ - The App ID of the DLC you want to install.  

HasNewDLCInstalled will report true when a DLC has finished installing.

**API Reference:**: [ISteamApps->InstallDLC](https://partner.steamgames.com/doc/api/ISteamApps#InstallDLC)

## UninstallDLC
> UninstallDLC(appID as integer)
> * _appID_ - The App ID of the DLC you want to uninstall.  

Uninstall a DLC.

_Note: This appears to take place after exiting the app._

**API Reference:**: [ISteamApps->UninstallDLC](https://partner.steamgames.com/doc/api/ISteamApps#UninstallDLC)

## GetDLCDownloadProgressJSON
> GetDLCDownloadProgressJSON(appID as integer) as string
> * _appID_ - The App ID of the DLC to monitor.  

Gets the download progress for DLC.

**Returns:** A JSON string of the download progress.
```
Type DownloadProgress_t
	AppID as integer			// If 0, the DLC is not currently downloading.
	BytesDownloaded as integer
	BytesTotal as integer
EndType
```

**API Reference:**: [ISteamApps->GetDlcDownloadProgress](https://partner.steamgames.com/doc/api/ISteamApps#GetDlcDownloadProgress)

## HasNewDLCInstalled
> HasNewDLCInstalled() as integer

Triggered after the current user gains ownership of DLC and that DLC is installed.

**Returns:** 1 when a DLC has finished installing; otherwise 0.

**API Reference:**: [ISteamApps->DlcInstalled_t](https://partner.steamgames.com/doc/api/ISteamApps#DlcInstalled_t)

## GetNewDLCInstalled
> GetNewDLCInstalled() as integer

HasNewDLCInstalled must be called prior to calling this function.

Gets the App ID of the newly installed DLC.

**Returns:** An App ID.

**API Reference:**: [ISteamApps->DlcInstalled_t](https://partner.steamgames.com/doc/api/ISteamApps#DlcInstalled_t)

