## GetAnalogActionOriginsJSON
> GetAnalogActionOriginsJSON(hInput as integer, hActionSet as integer, hAnalogAction as integer) as string
> * _hInput_ - The handle of the input you want to query.  
> * _hActionSet_ - The handle of the action set you want to query.  
> * _hAnalogAction_ - The handle of the analog action you want to query.  

Get the origin(s) for an analog action within an action set by filling originsOut with EInputActionOrigin handles.
Use this to display the appropriate on-screen prompt for the action.

**Returns:** The number of origins supplied in originsOut.

**API Reference:**: [ISteamController->GetAnalogActionOrigins](https://partner.steamgames.com/doc/api/ISteamController#GetAnalogActionOrigins)

## GetDigitalActionOriginsJSON
> GetDigitalActionOriginsJSON(hInput as integer, hActionSet as integer, hDigitalAction as integer) as string
> * _hInput_ - The handle of the input you want to query.  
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

## GetActionOriginFromXboxOrigin
> GetActionOriginFromXboxOrigin(hInput as integer, [eOrigin as integer](https://partner.steamgames.com/doc/api/ISteamInput#EXboxOrigin)) as integer
> * _hInput_ - The handle of the input you want to query.  
> * _eOrigin_ - The Xbox controller origin.  

Get the equivalent ActionOrigin for a given Xbox controller origin.
This can be chained with GetGlyphForActionOrigin to provide future proof glyphs for non-Steam Input API action games.

Note - this only translates the buttons directly and doesn't take into account any remapping a user has made in their configuration

**Returns:** The ActionOrigin for a given Xbox controller origin.

**API Reference:**: [ISteamInput->GetActionOriginFromXboxOrigin](https://partner.steamgames.com/doc/api/ISteamInput#GetActionOriginFromXboxOrigin), [ISteamInput->EInputActionOrigin](https://partner.steamgames.com/doc/api/ISteamInput#EInputActionOrigin), [ISteamInput->EXboxOrigin](https://partner.steamgames.com/doc/api/ISteamInput#EXboxOrigin)

## GetStringForXboxOrigin
> GetStringForXboxOrigin([eOrigin as integer](https://partner.steamgames.com/doc/api/ISteamInput#EXboxOrigin)) as string
> * _eOrigin_ - The Xbox controller origin.  

Returns a localized string (from Steam's language setting) for the specified Xbox controller origin.

**Returns:** The localized string for the specified Xbox controller origin.

**API Reference:**: [ISteamInput->GetStringForXboxOrigin](https://partner.steamgames.com/doc/api/ISteamInput#GetStringForXboxOrigin), [ISteamInput->EXboxOrigin](https://partner.steamgames.com/doc/api/ISteamInput#EXboxOrigin)

## GetGlyphForXboxOrigin
> GetGlyphForXboxOrigin([eOrigin as integer](https://partner.steamgames.com/doc/api/ISteamInput#EXboxOrigin)) as string
> * _eOrigin_ - The Xbox controller origin.  

Returns the local path to art for the on-screen glyph for a particular Xbox controller origin.

**Returns:** The path to art for the on-screen glyph for a particular Xbox controller origin.

**API Reference:**: [ISteamInput->GetGlyphForXboxOrigin](https://partner.steamgames.com/doc/api/ISteamInput#GetGlyphForXboxOrigin), [ISteamInput->EXboxOrigin](https://partner.steamgames.com/doc/api/ISteamInput#EXboxOrigin)

## TranslateActionOrigin
> TranslateActionOrigin([eDestinationInputType as integer](https://partner.steamgames.com/doc/api/ISteamInput#ESteamInputType), [eSourceOrigin as integer](https://partner.steamgames.com/doc/api/ISteamInput#EInputActionOrigin)) as integer
> * _eDestinationInputType_ - The input type to convert from.  
> * _eSourceOrigin_ - The action origin to convert from.  

Convert an origin to another controller type.
For inputs not present on the other controller type this will return k_EInputActionOrigin_None.

When a new input type is added you will be able to pass in k_ESteamInputType_Unknown amd the closest 
origin that your version of the SDK regonized will be returned
ex: if a Playstation 5 controller was released this function would return Playstation 4 origins.

**Returns:** The action origin for the destination input type.

**API Reference:**: [ISteamInput->TranslateActionOrigin](https://partner.steamgames.com/doc/api/ISteamInput#TranslateActionOrigin), [ISteamInput->EInputActionOrigin](https://partner.steamgames.com/doc/api/ISteamInput#EInputActionOrigin), [ISteamInput->ESteamInputType](https://partner.steamgames.com/doc/api/ISteamInput#ESteamInputType)

