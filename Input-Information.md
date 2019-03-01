See the [Steam Input](https://partner.steamgames.com/doc/features/steam_input) documentation for more information.
[Steam Controller](https://partner.steamgames.com/doc/features/steam_controller) has been deprecated.

Until the Steam Input API documentation has been posted, this will still link to ISteamController.

See also [Getting Started for Developers](https://partner.steamgames.com/doc/features/steam_controller/getting_started_for_devs).

## InitSteamInput
> InitSteamInput() as integer

Must be called when starting use of the ISteamInput interface.

**Returns:** Always 1 if the Steam plugin has been initialized; otherwise 0.

**API Reference:**: [ISteamController->Init](https://partner.steamgames.com/doc/api/ISteamController#Init)

## ShutdownSteamInput
> ShutdownSteamInput() as integer

Must be called when ending use of the Steam Input interface.

This is called within Shutdown and also while unloading the plugin, so calling it explictly should not be necessary.

**Returns:** Always 1 if the Steam plugin has been initialized; otherwise 0.

**API Reference:**: [ISteamController->Shutdown](https://partner.steamgames.com/doc/api/ISteamController#Shutdown)

## GetConnectedControllers
> GetConnectedControllers() as integer

Enumerates currently connected controllers.

Must be called before controllers can be used because it loads the internal input handles.

**Returns:** The number of inputs found.

**API Reference:**: [ISteamController->GetConnectedControllers](https://partner.steamgames.com/doc/api/ISteamController#GetConnectedControllers)

## GetInputTypeForHandle
> GetInputTypeForHandle(hInput as integer) as integer
> * _hInput_ - The handle of the input.  

Returns the input type (device model) for the specified input. This tells you if a given input is a Steam controller, XBox 360 controller, PS4 controller, etc.

**Returns:** Returns the input type (device model) for the specified input.

**API Reference:**: [ISteamController->GetInputTypeForHandle](https://partner.steamgames.com/doc/api/ISteamController#GetInputTypeForHandle)

## RunFrame
> RunFrame()

Synchronize API state with the latest Steam Input inputs available.
This is performed automatically by RunCallbacks, but for the absolute lowest possible latency, you can call this directly before reading input state.

**API Reference:**: [ISteamController->RunFrame](https://partner.steamgames.com/doc/api/ISteamController#RunFrame)

## ShowBindingPanel
> ShowBindingPanel(hInput as integer) as integer
> * _hInput_ - The handle of the input you want to bring up the binding screen for.  

Invokes the Steam overlay and brings up the binding screen.

**Returns:** 1 for success; 0 if overlay is disabled/unavailable, or the user is not in Big Picture Mode.

**API Reference:**: [ISteamController->ShowBindingPanel](https://partner.steamgames.com/doc/api/ISteamController#ShowBindingPanel)

