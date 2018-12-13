## IsCloudEnabledForAccount
> IsCloudEnabledForAccount() as integer

Checks if the account wide Steam Cloud setting is enabled for this user; or if they disabled it in the Settings->Cloud dialog.

Ensure that you are also checking IsCloudEnabledForApp, as these two options are mutually exclusive.

**Returns:** 1 if Steam Cloud is enabled for this account; otherwise, 0.

**API Reference:**: [ISteamRemoteStorage->IsCloudEnabledForAccount

https://partner.steamgames.com/doc/api/ISteamRemoteStorage](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#IsCloudEnabledForAccount

https://partner.steamgames.com/doc/api/ISteamRemoteStorage)

## IsCloudEnabledForApp
> IsCloudEnabledForApp() as integer

Checks if the per game Steam Cloud setting is enabled for this user; or if they disabled it in the Game Properties->Update dialog.

Ensure that you are also checking IsCloudEnabledForAccount, as these two options are mutually exclusive.

It's generally recommended that you allow the user to toggle this setting within your in-game options, you can toggle it with SetCloudEnabledForApp.

**Returns:** 1 if Steam Cloud is enabled for this app; otherwise, 0.

**API Reference:**: [ISteamRemoteStorage->IsCloudEnabledForApp](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#IsCloudEnabledForApp)

## SetCloudEnabledForApp
> SetCloudEnabledForApp(enabled as integer)
> * _enabled_ - 1 to enabled or 0 to disable the Steam Cloud for this application.  

Toggles whether the Steam Cloud is enabled for your application.

This setting can be queried with IsCloudEnabledForApp.

**NOTE:** This must only ever be called as the direct result of the user explicitly requesting that it's enabled or not. 
This is typically accomplished with a checkbox within your in-game options.

**API Reference:**: [ISteamRemoteStorage->SetCloudEnabledForApp](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#SetCloudEnabledForApp)

## GetCloudQuotaAvailable
> GetCloudQuotaAvailable() as integer

Gets the number of bytes available in the user's Steam Cloud storage.

**Returns:** An integer.

**API Reference:**: [ISteamRemoteStorage->GetQuota](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetQuota)

## GetCloudQuotaTotal
> GetCloudQuotaTotal() as integer

Gets the total amount of bytes the user has access to in the user's Steam Cloud storage.

**Returns:** An integer.

**API Reference:**: [ISteamRemoteStorage->GetQuota](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetQuota)

## GetCloudQuotaJSON
> GetCloudQuotaJSON() as string

Gets the number of bytes available, and total on the user's Steam Cloud storage.

**Returns:** A JSON string with the quote information. (See steam_constants.agc)
```
Type CloudQuota_t
	Available as integer	// The number of bytes available.
	Total as integer		// Total amount of bytes the user has access to.
EndType
```

**API Reference:**: [ISteamRemoteStorage->GetQuota](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetQuota)

