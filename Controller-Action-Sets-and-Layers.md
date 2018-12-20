## ActivateActionSet
> ActivateActionSet(hController as integer, hActionSet as integer)
> * _hController_ - The handle of the controller you want to activate an action set for.  
> * _hActionSet_ - The handle of the action set you want to activate.  

Reconfigure the controller to use the specified action set (ie "Menu", "Walk", or "Drive").

This is cheap, and can be safely called repeatedly. It's often easier to repeatedly call it in your state loops, instead of trying to place it in all of your state transitions.

**API Reference:**: [ISteamController->ActivateActionSet](https://partner.steamgames.com/doc/api/ISteamController#ActivateActionSet)

## GetActionSetHandle
> GetActionSetHandle(actionSetName as string) as integer
> * _actionSetName_ - The string identifier of an action set defined in the game's VDF file.  

Lookup the handle for an Action Set. Best to do this once on startup, and store the handles for all future API calls.

**Returns:** The handle of the specified action set.

**API Reference:**: [ISteamController->GetActionSetHandle](https://partner.steamgames.com/doc/api/ISteamController#GetActionSetHandle)

## GetCurrentActionSet
> GetCurrentActionSet(hController as integer) as integer
> * _hController_ - The handle of the controller you want to query.  

Get the currently active action set for the specified controller.

**Returns:** The handle of the action set activated for the specified controller.

**API Reference:**: [ISteamController->GetCurrentActionSet](https://partner.steamgames.com/doc/api/ISteamController#GetCurrentActionSet)

## ActivateActionSetLayer
> ActivateActionSetLayer(hController as integer, hActionSetLayer as integer)
> * _hController_ - The handle of the controller you want to activate an action set layer for.  
> * _hActionSetLayer_ - The handle of the action set layer you want to activate.  

Reconfigure the controller to use the specified action set layer.

**API Reference:**: [ISteamController->ActivateActionSetLayer](https://partner.steamgames.com/doc/api/ISteamController#ActivateActionSetLayer)

## DeactivateActionSetLayer
> DeactivateActionSetLayer(hController as integer, hActionSetLayer as integer)
> * _hController_ - The handle of the controller you want to deactivate an action set layer for.  
> * _hActionSetLayer_ - The handle of the action set layer you want to deactivate.  

Reconfigure the controller to stop using the specified action set layer.

**API Reference:**: [ISteamController->DeactivateActionSetLayer](https://partner.steamgames.com/doc/api/ISteamController#DeactivateActionSetLayer)

## DeactivateAllActionSetLayers
> DeactivateAllActionSetLayers(hController as integer)
> * _hController_ - The handle of the controller you want to deactivate all action set layers for.  

Reconfigure the controller to stop using all action set layers.

**API Reference:**: [ISteamController->DeactivateAllActionSetLayers](https://partner.steamgames.com/doc/api/ISteamController#DeactivateAllActionSetLayers)

## GetActiveActionSetLayersJSON
> GetActiveActionSetLayersJSON(hController as integer) as string
> * _hController_ - The handle of the controller you want to get active action set layers for.  

Gets the active action set layers for the given controller.

**Returns:** A JSON integer array of active action set layers.

**API Reference:**: [ISteamController->GetActiveActionSetLayers](https://partner.steamgames.com/doc/api/ISteamController#GetActiveActionSetLayers)

