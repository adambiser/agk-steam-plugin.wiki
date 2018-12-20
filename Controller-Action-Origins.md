## GetAnalogActionOriginsJSON
> GetAnalogActionOriginsJSON(hController as integer, hActionSet as integer, hAnalogAction as integer) as string
> * _hController_ - The handle of the controller you want to query.  
> * _hActionSet_ - The handle of the action set you want to query.  
> * _hAnalogAction_ - The handle of the analog action you want to query.  

Get the origin(s) for an analog action within an action set by filling originsOut with EControllerActionOrigin handles.
Use this to display the appropriate on-screen prompt for the action.

**Returns:** The number of origins supplied in originsOut.

**API Reference:**: [ISteamController->GetAnalogActionOrigins](https://partner.steamgames.com/doc/api/ISteamController#GetAnalogActionOrigins)

## GetDigitalActionOriginsJSON
> GetDigitalActionOriginsJSON(hController as integer, hActionSet as integer, hDigitalAction as integer) as string
> * _hController_ - The handle of the controller you want to query.  
> * _hActionSet_ - The handle of the action set you want to query.  
> * _hDigitalAction_ - The handle of the digital aciton you want to query.  

Get a JSON integer array the origin(s) for a digital action within an action set.
Use this to display the appropriate on-screen prompt for the action.

**Returns:** A JSON integer array of the action origins.

**API Reference:**: [ISteamController->GetDigitalActionOrigins](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionOrigins)

## GetGlyphForActionOrigin
> GetGlyphForActionOrigin(eOrigin as integer) as string
> * _eOrigin_ - The origin you want to get the glyph for.  

Get a local path to art for on-screen glyph for a particular origin.

**Returns:** The path to the png file for the glyph.

**API Reference:**: [ISteamController->GetGlyphForActionOrigin](https://partner.steamgames.com/doc/api/ISteamController#GetGlyphForActionOrigin), [ISteamController->EControllerActionOrigin](https://partner.steamgames.com/doc/api/ISteamController#EControllerActionOrigin)

## GetStringForActionOrigin
> GetStringForActionOrigin(eOrigin as integer) as string
> * _eOrigin_ - The origin you want to get the string for.  

Returns a localized string (from Steam's language setting) for the specified origin.

**Returns:** The localized string for the specified origin.

**API Reference:**: [ISteamController->GetStringForActionOrigin](https://partner.steamgames.com/doc/api/ISteamController#GetStringForActionOrigin), [ISteamController->EControllerActionOrigin](https://partner.steamgames.com/doc/api/ISteamController#EControllerActionOrigin)

