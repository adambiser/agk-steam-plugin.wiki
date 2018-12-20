See the [Steam Input](https://partner.steamgames.com/doc/features/steam_controller) documentation for more information.

See also [Getting Started for Developers](https://partner.steamgames.com/doc/features/steam_controller/getting_started_for_devs).

## InitSteamController
> InitSteamController() as integer

Must be called when starting use of the ISteamController interface.

**Returns:** Always 1 if the Steam plugin has been initialized; otherwise 0.

**API Reference:**: [ISteamController->Init](https://partner.steamgames.com/doc/api/ISteamController#Init)

## ShutdownSteamController
> ShutdownSteamController() as integer

Must be called when ending use of the Steam Controller interface.

This is called within Shutdown and also while unloading the plugin, so calling it explictly should not be necessary.

**Returns:** Always 1 if the Steam plugin has been initialized; otherwise 0.

**API Reference:**: [ISteamController->Shutdown](https://partner.steamgames.com/doc/api/ISteamController#Shutdown)

## GetConnectedControllers
> GetConnectedControllers() as integer

Enumerates currently connected controllers.

Must be called before controllers can be used because it loads the internal controller handles.

**Returns:** The number of controllers found.

**API Reference:**: [ISteamController->GetConnectedControllers](https://partner.steamgames.com/doc/api/ISteamController#GetConnectedControllers)

## GetInputTypeForHandle
> GetInputTypeForHandle(hController as integer) as integer
> * _hController_ - The handle of the controller.  

Returns the input type (device model) for the specified controller. This tells you if a given controller is a Steam controller, XBox 360 controller, PS4 controller, etc.

**Returns:** Returns the input type (device model) for the specified controller.

**API Reference:**: [ISteamController->GetInputTypeForHandle](https://partner.steamgames.com/doc/api/ISteamController#GetInputTypeForHandle)

## RunFrame
> RunFrame()

Synchronize API state with the latest Steam Controller inputs available.
This is performed automatically by RunCallbacks, but for the absolute lowest possible latency, you can call this directly before reading controller state.

**API Reference:**: [ISteamController->RunFrame](https://partner.steamgames.com/doc/api/ISteamController#RunFrame)

## ShowBindingPanel
> ShowBindingPanel(hController as integer) as integer
> * _hController_ - The handle of the controller you want to bring up the binding screen for.  

Invokes the Steam overlay and brings up the binding screen.

**Returns:** 1 for success; 0 if overlay is disabled/unavailable, or the user is not in Big Picture Mode.

**API Reference:**: [ISteamController->ShowBindingPanel](https://partner.steamgames.com/doc/api/ISteamController#ShowBindingPanel)

