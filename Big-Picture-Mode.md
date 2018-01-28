# IsSteamInBigPictureMode
**Syntax:**<br>
IsSteamInBigPictureMode() as integer
<br>**Description:**<br>
Checks if Steam & the Steam Overlay are running in Big Picture mode.
<br>**Returns:**<br>
1 if in Big Picture Mode; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->IsSteamInBigPictureMode](https://partner.steamgames.com/doc/api/ISteamUtils#IsSteamInBigPictureMode)

# ShowGamepadTextInput
**Syntax:**<br>
ShowGamepadTextInput([eInputMode as integer](https://partner.steamgames.com/doc/api/ISteamUtils#EGamepadTextInputMode), [eLineInputMode as integer](https://partner.steamgames.com/doc/api/ISteamUtils#EGamepadTextInputLineMode), description as string, charMax as integer, existingText as string) as integer
<br>**Description:**<br>
Activates the Big Picture text input dialog which only supports gamepad input.

Note: charMax is limited to 512 characters.
<br>**Returns:**<br>
1 if the input overlay opens; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->ShowGamepadTextInput](https://partner.steamgames.com/doc/api/ISteamUtils#ShowGamepadTextInput)

# HasGamepadTextInputDismissedInfo
**Syntax:**<br>
HasGamepadTextInputDismissedInfo() as integer
<br>**Description:**<br>
Returns 1 when the big picture gamepad text input has been closed.
<br>**Returns:**<br>
1 when the big picture gamepad text input has closed; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->GamepadTextInputDismissed_t](https://partner.steamgames.com/doc/api/ISteamUtils#GamepadTextInputDismissed_t)

# GetGamepadTextInputDismissedInfoJSON
**Syntax:**<br>
GetGamepadTextInputDismissedInfoJSON() as string
<br>**Description:**<br>
HasGamepadTextInputDismissedInfo should be checked prior to calling this function.

Gets the result of big picture gamepad text input.
<br>**Returns:**<br>
A JSON string with this structure.  (See steam_constants.agc)
```
Type GamepadTextInputDismissedInfo_t
	Submitted as integer	// 1 when the user submitted text. 0 when the user cancels.
	Text as string
EndType
```
<br>**API Reference:**<br>
[ISteamUtils->GamepadTextInputDismissed_t](https://partner.steamgames.com/doc/api/ISteamUtils#GamepadTextInputDismissed_t)
