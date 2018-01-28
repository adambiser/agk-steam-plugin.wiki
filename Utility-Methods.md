# GetCurrentBatteryPower
**Syntax:**<br>
GetCurrentBatteryPower() as integer
<br>**Description:**<br>
Gets the current amount of battery power on the computer.
<br>**Returns:**<br>
The current batter power as a percentage, from 0 to 100, or 255 when on AC power.
<br>**API Reference:**<br>
[ISteamUtils->GetCurrentBatteryPower](https://partner.steamgames.com/doc/api/ISteamUtils#GetCurrentBatteryPower)

# HasLowBatteryWarning
**Syntax:**<br>
HasLowBatteryWarning() as integer
<br>**Description:**<br>
Tests when running on a laptop and there is less than 10 minutes of battery.  Fires every minute afterwards.
This method returns 1 once per warning.  It is not reported as an on going effect.
<br>**Returns:**<br>
1 when there is a low battery warning; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->LowBatteryPower_t](https://partner.steamgames.com/doc/api/ISteamUtils#LowBatteryPower_t)

# GetMinutesBatteryLeft
**Syntax:**<br>
GetMinutesBatteryLeft() as integer
<br>**Description:**<br>
HasLowBatteryWarning should be checked before calling this method.

Reports the estimate battery life in minutes when a low battery warning occurs.
<br>**Returns:**<br>
Battery life in minutes.
<br>**API Reference:**<br>
[ISteamUtils->LowBatteryPower_t](https://partner.steamgames.com/doc/api/ISteamUtils#LowBatteryPower_t)

# GetIPCCallCount
**Syntax:**<br>
GetIPCCallCount() as integer
<br>**Description:**<br>
Returns the number of Inter-Process Communication calls made since the last time this function was called.
<br>**Returns:**<br>
An integer.
<br>**API Reference:**<br>
[ISteamUtils->GetIPCCallCount](https://partner.steamgames.com/doc/api/ISteamUtils#GetIPCCallCount)

# GetIPCountry
**Syntax:**<br>
GetIPCountry() as string
<br>**Description:**<br>
Returns the 2 character ISO 3166-1-alpha-2 format country code which client is running in.
<br>**Returns:**<br>
A two character string.
<br>**API Reference:**<br>
[ISteamUtils->GetIPCountry](https://partner.steamgames.com/doc/api/ISteamUtils#GetIPCountry)

# HasIPCountryChanged
**Syntax:**<br>
HasIPCountryChanged() as integer
<br>**Description:**<br>
Reports when the country of the user has changed.  Use GetIPCountry to get the new value.
<br>**Returns:**<br>
1 when the country has changed; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->IPCountry_t](https://partner.steamgames.com/doc/api/ISteamUtils#IPCountry_t)

# GetSecondsSinceAppActive
**Syntax:**<br>
GetSecondsSinceAppActive() as integer
<br>**Description:**<br>
Returns the number of seconds since the application was active.
<br>**Returns:**<br>
An integer.
<br>**API Reference:**<br>
[ISteamUtils->GetSecondsSinceAppActive](https://partner.steamgames.com/doc/api/ISteamUtils#GetSecondsSinceAppActive)

# GetSecondsSinceComputerActive
**Syntax:**<br>
GetSecondsSinceComputerActive() as integer
<br>**Description:**<br>
Returns the number of seconds since the user last moved the mouse.
<br>**Returns:**<br>
An integer
<br>**API Reference:**<br>
[ISteamUtils->GetSecondsSinceComputerActive](https://partner.steamgames.com/doc/api/ISteamUtils#GetSecondsSinceComputerActive)

# GetServerRealTime
**Syntax:**<br>
GetServerRealTime() as integer
<br>**Description:**<br>
Returns the Steam server time in Unix epoch format.
<br>**Returns:**<br>
An integer.
<br>**API Reference:**<br>
[ISteamUtils->GetServerRealTime](https://partner.steamgames.com/doc/api/ISteamUtils#GetServerRealTime)

# GetSteamUILanguage
**Syntax:**<br>
GetSteamUILanguage() as string
<br>**Description:**<br>
Returns the language the steam client is running in.

You probably want ISteamApps::GetCurrentGameLanguage instead, this should only be used in very special cases.
<br>**Returns:**<br>
A string.
<br>**API Reference:**<br>
[ISteamUtils->GetSteamUILanguage](https://partner.steamgames.com/doc/api/ISteamUtils#GetSteamUILanguage)

# IsOverlayEnabled
**Syntax:**<br>
IsOverlayEnabled() as integer
<br>**Description:**<br>
Checks if the Steam Overlay is running & the user can access it.

The overlay process could take a few seconds to start & hook the game process, so this function will initially return false while the overlay is loading.
<br>**Returns:**<br>
1 when the overlay is enabled; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->IsOverlayEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#IsOverlayEnabled)

# SetOverlayNotificationInset
**Syntax:**<br>
SetOverlayNotificationInset(horizontalInset as integer, verticalInset as integer)
<br>**Description:**<br>
Sets the inset of the overlay notification from the corner specified by SetOverlayNotificationPosition.
<br>**API Reference:**<br>
[ISteamUtils->SetOverlayNotificationInset](https://partner.steamgames.com/doc/api/ISteamUtils#SetOverlayNotificationInset)

# SetOverlayNotificationPosition
**Syntax:**<br>
SetOverlayNotificationPosition([eNotificationPosition as integer](https://partner.steamgames.com/doc/api/steam_api#ENotificationPosition))
<br>**Description:**<br>
Sets which corner the Steam overlay notification popup should display itself in.
<br>**API Reference:**<br>
[ISteamUtils->SetOverlayNotificationPosition](https://partner.steamgames.com/doc/api/ISteamUtils#SetOverlayNotificationPosition)

# IsSteamShuttingDown
**Syntax:**<br>
IsSteamShuttingDown() as integer
<br>**Description:**<br>
Called when Steam wants to shutdown.
<br>**Returns:**<br>
1 when Steam is shutting down; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->SteamShutdown_t](https://partner.steamgames.com/doc/api/ISteamUtils#SteamShutdown_t)

# SetWarningMessageHook
**Syntax:**<br>
SetWarningMessageHook()
<br>**Description:**<br>
Sets a warning message hook within the plugin to receive Steam API warnings and info messages and output them to AGK's Debug Log.

_Note: I have never seen a warning show up and don't know how to force one to fire, so I can only assume the plugin code is correct._
<br>**API Reference:**<br>
[ISteamUtils->SetWarningMessageHook](https://partner.steamgames.com/doc/api/ISteamUtils#SetWarningMessageHook)
