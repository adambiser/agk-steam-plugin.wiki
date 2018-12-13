## IsSteamInBigPictureMode
> IsSteamInBigPictureMode() as integer

Checks if Steam and the Steam Overlay are running in Big Picture mode.

**Returns:** 1 if in Big Picture Mode; otherwise 0.

**API Reference:**: [ISteamUtils->IsSteamInBigPictureMode](https://partner.steamgames.com/doc/api/ISteamUtils#IsSteamInBigPictureMode)

## ShowGamepadTextInput
> ShowGamepadTextInput([eInputMode as integer](https://partner.steamgames.com/doc/api/ISteamUtils#EGamepadTextInputMode), [eLineInputMode as integer](https://partner.steamgames.com/doc/api/ISteamUtils#EGamepadTextInputLineMode), description as string, charMax as integer, existingText as string) as integer
> * _eInputMode_ - Selects the input mode to use, either Normal or Password (hidden text).  
> * _eLineInputMode_ - Controls whether to use single or multi line input.  
> * _description_ - Sets the description that should inform the user what the input dialog is for.  
> * _charMax_ - The maximum number of characters that the user can input.  
> * _existingText_ - Sets the preexisting text which the user can edit.  

Activates the Big Picture text input dialog which only supports gamepad input.

Note: charMax is limited to 512 characters.

**Returns:** 1 if the input overlay opens; otherwise 0.

**API Reference:**: [ISteamUtils->ShowGamepadTextInput](https://partner.steamgames.com/doc/api/ISteamUtils#ShowGamepadTextInput), [ISteamUtils->EGamepadTextInputMode](https://partner.steamgames.com/doc/api/ISteamUtils#EGamepadTextInputMode), [ISteamUtils->EGamepadTextInputLineMode](https://partner.steamgames.com/doc/api/ISteamUtils#EGamepadTextInputLineMode)

## HasGamepadTextInputDismissedInfo
> HasGamepadTextInputDismissedInfo() as integer

Returns 1 when the big picture gamepad text input has been closed.

**Returns:** 1 when the big picture gamepad text input has closed; otherwise 0.

**API Reference:**: [ISteamUtils->GamepadTextInputDismissed_t](https://partner.steamgames.com/doc/api/ISteamUtils#GamepadTextInputDismissed_t)

## GetGamepadTextInputDismissedInfoJSON
> GetGamepadTextInputDismissedInfoJSON() as string

HasGamepadTextInputDismissedInfo should be checked prior to calling this function.

Gets the result of big picture gamepad text input.

**Returns:** A JSON string with this structure.  (See steam_constants.agc)
```
Type GamepadTextInputDismissedInfo_t
	Submitted as integer	// 1 when the user submitted text. 0 when the user cancels.
	Text as string
EndType
```

**API Reference:**: [ISteamUtils->GamepadTextInputDismissed_t](https://partner.steamgames.com/doc/api/ISteamUtils#GamepadTextInputDismissed_t)

