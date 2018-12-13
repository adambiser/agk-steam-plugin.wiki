## GetCurrentBatteryPower
> GetCurrentBatteryPower() as integer

Gets the current amount of battery power on the computer.

**Returns:** The current batter power as a percentage, from 0 to 100, or 255 when on AC power.

**API Reference:**: [ISteamUtils->GetCurrentBatteryPower](https://partner.steamgames.com/doc/api/ISteamUtils#GetCurrentBatteryPower)

## HasLowBatteryWarning
> HasLowBatteryWarning() as integer

Tests when running on a laptop and there is less than 10 minutes of battery.  Fires every minute afterwards.
This method returns 1 once per warning.  It is not reported as an on going effect.

**Returns:** 1 when there is a low battery warning; otherwise 0.

**API Reference:**: [ISteamUtils->LowBatteryPower_t](https://partner.steamgames.com/doc/api/ISteamUtils#LowBatteryPower_t)

## GetMinutesBatteryLeft
> GetMinutesBatteryLeft() as integer

HasLowBatteryWarning should be checked before calling this method.

Reports the estimate battery life in minutes when a low battery warning occurs.

**Returns:** Battery life in minutes.

**API Reference:**: [ISteamUtils->LowBatteryPower_t](https://partner.steamgames.com/doc/api/ISteamUtils#LowBatteryPower_t)

## GetIPCCallCount
> GetIPCCallCount() as integer

Returns the number of Inter-Process Communication calls made since the last time this function was called.

Used for perf debugging so you can determine how many IPC (Inter-Process Communication) calls your game makes per frame
Every IPC call is at minimum a thread context switch if not a process one so you want to rate control how often you do them.

**Returns:** An integer.

**API Reference:**: [ISteamUtils->GetIPCCallCount](https://partner.steamgames.com/doc/api/ISteamUtils#GetIPCCallCount)

## GetIPCountry
> GetIPCountry() as string

Returns the 2 character ISO 3166-1-alpha-2 format country code which client is running in.

**Returns:** A two character string.

**API Reference:**: [ISteamUtils->GetIPCountry](https://partner.steamgames.com/doc/api/ISteamUtils#GetIPCountry)

## HasIPCountryChanged
> HasIPCountryChanged() as integer

Reports when the country of the user has changed.  Use GetIPCountry to get the new value.

**Returns:** 1 when the country has changed; otherwise 0.

**API Reference:**: [ISteamUtils->IPCountry_t](https://partner.steamgames.com/doc/api/ISteamUtils#IPCountry_t)

## GetSecondsSinceAppActive
> GetSecondsSinceAppActive() as integer

Returns the number of seconds since the application was active.

**Returns:** An integer.

**API Reference:**: [ISteamUtils->GetSecondsSinceAppActive](https://partner.steamgames.com/doc/api/ISteamUtils#GetSecondsSinceAppActive)

## GetSecondsSinceComputerActive
> GetSecondsSinceComputerActive() as integer

Returns the number of seconds since the user last moved the mouse.

**Returns:** An integer

**API Reference:**: [ISteamUtils->GetSecondsSinceComputerActive](https://partner.steamgames.com/doc/api/ISteamUtils#GetSecondsSinceComputerActive)

## GetServerRealTime
> GetServerRealTime() as integer

Returns the Steam server time in Unix epoch format.

**Returns:** An integer.

**API Reference:**: [ISteamUtils->GetServerRealTime](https://partner.steamgames.com/doc/api/ISteamUtils#GetServerRealTime)

## GetSteamUILanguage
> GetSteamUILanguage() as string

Returns the language the steam client is running in.

You probably want GetCurrentGameLanguage instead, this should only be used in very special cases.

**Returns:** A string.

**API Reference:**: [ISteamUtils->GetSteamUILanguage](https://partner.steamgames.com/doc/api/ISteamUtils#GetSteamUILanguage)

## IsSteamShuttingDown
> IsSteamShuttingDown() as integer

Called when Steam wants to shutdown.

**Returns:** 1 when Steam is shutting down; otherwise 0.

**API Reference:**: [ISteamUtils->SteamShutdown_t](https://partner.steamgames.com/doc/api/ISteamUtils#SteamShutdown_t)

## SetWarningMessageHook
> SetWarningMessageHook()

Sets a warning message hook within the plugin to receive Steam API warnings and info messages and output them to AGK's Debug Log.

_Note: I have never seen a warning show up and don't know how to force one to fire, so I can only assume the plugin code is correct._

**API Reference:**: [ISteamUtils->SetWarningMessageHook](https://partner.steamgames.com/doc/api/ISteamUtils#SetWarningMessageHook)

