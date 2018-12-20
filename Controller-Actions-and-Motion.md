## GetAnalogActionData
> GetAnalogActionData(hController as integer, hAnalogAction as integer)
> * _hController_ - The handle of the controller you want to query.  
> * _hAnalogAction_ - The handle of the analog action you want to query.  

Reads and stores the current state of the supplied analog game action so that it can be returned by GetAnalogActionDataActive, GetAnalogActionDataMode, GetAnalogActionDataX, and GetAnalogActionDataY.

**API Reference:**: [ISteamController->GetAnalogActionData](https://partner.steamgames.com/doc/api/ISteamController#GetAnalogActionData), [ISteamController->ControllerAnalogActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerAnalogActionData_t)

## GetAnalogActionDataActive
> GetAnalogActionDataActive() as integer

Returns the current availability to be bound in the active action set of the analog game action read by the last GetAnalogActionData call.

**NOTE:**
GetAnalogActionData MUST be called in order to populate the value returned by this method.

**Returns:** Whether or not this action is currently available to be bound in the active action set.

**API Reference:**: [ISteamController->GetAnalogActionData](https://partner.steamgames.com/doc/api/ISteamController#GetAnalogActionData), [ISteamController->ControllerAnalogActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerAnalogActionData_t)

## GetAnalogActionDataMode
> GetAnalogActionDataMode() as integer

Returns the type of data coming from this action as read by the last GetAnalogActionData call

**NOTE:**
GetAnalogActionData MUST be called in order to populate the value returned by this method.

**Returns:** The type of data coming from this action, this will match what was specified in the action set's VDF definition.

**API Reference:**: [ISteamController->GetAnalogActionData](https://partner.steamgames.com/doc/api/ISteamController#GetAnalogActionData), [ISteamController->ControllerAnalogActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerAnalogActionData_t)

## GetAnalogActionDataX
> GetAnalogActionDataX() as float

Returns the current state of this action on the horizontal axis read by the last GetAnalogActionData call

**NOTE:**
GetAnalogActionData MUST be called in order to populate the value returned by this method.

**Returns:** The current state of this action on the horizontal axis.

**API Reference:**: [ISteamController->GetAnalogActionData](https://partner.steamgames.com/doc/api/ISteamController#GetAnalogActionData), [ISteamController->ControllerAnalogActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerAnalogActionData_t)

## GetAnalogActionDataY
> GetAnalogActionDataY() as float

Returns the current state of this action on the vertical axis read by the last GetAnalogActionData call

**NOTE:**
GetAnalogActionData MUST be called in order to populate the value returned by this method.

**Returns:** The current state of this action on the vertical axis.

**API Reference:**: [ISteamController->GetAnalogActionData](https://partner.steamgames.com/doc/api/ISteamController#GetAnalogActionData), [ISteamController->ControllerAnalogActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerAnalogActionData_t)

## GetAnalogActionHandle
> GetAnalogActionHandle(actionName as string) as integer
> * _actionName_ - The string identifier of the analog action defined in the game's VDF file.  

Get the handle of the specified Analog action.

**NOTE:** This function does not take an action set handle parameter. That means that each action in your VDF file must have a unique string identifier.
In other words, if you use an action called "up" in two different action sets, this function will only ever return one of them and the other will be ignored.

**Returns:** The analog action handle.

**API Reference:**: [ISteamController->GetAnalogActionHandle](https://partner.steamgames.com/doc/api/ISteamController#GetAnalogActionHandle)

## StopAnalogActionMomentum
> StopAnalogActionMomentum(hController as integer, hAnalogAction as integer)
> * _hController_ - The handle of the controller to affect.  
> * _hAnalogAction_ - The analog action handle to stop momentum for.  

Stops the momentum of an analog action (where applicable, ie a touchpad w/ virtual trackball settings).

**API Reference:**: [ISteamController->StopAnalogActionMomentum](https://partner.steamgames.com/doc/api/ISteamController#StopAnalogActionMomentum)

## GetDigitalActionData
> GetDigitalActionData(hController as integer, hDigitalAction as integer)
> * _hController_ - The handle of the controller you want to query.  
> * _hDigitalAction_ - The handle of the digital action you want to query.  

Reads and stores the current state of the supplied digital game action so that it can be returned by GetDigitalActionDataActive and GetDigitalActionDataState.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetDigitalActionDataActive
> GetDigitalActionDataActive() as integer

Returns the current availability to be bound in the active action set of the digital game action read by the last GetDigitalActionData call.

**NOTE:**  
GetDigitalActionData MUST be called in order to populate the value returned by this method.

**Returns:** Whether or not this action is currently available to be bound in the active action set.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetDigitalActionDataState
> GetDigitalActionDataState() as integer

Returns the current state of the digital game action read by the last GetDigitalActionData call.

**NOTE:**
GetDigitalActionData MUST be called in order to populate the value returned by this method.

**Returns:** The current state of this action; 1 if the action is currently pressed, otherwise 0.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetDigitalActionHandle
> GetDigitalActionHandle(actionName as string) as integer
> * _actionName_ - The string identifier of the digital action defined in the game's VDF file.  

Get the handle of the specified digital action.

**NOTE:** This function does not take an action set handle parameter. That means that each action in your VDF file must have a unique string identifier.
In other words, if you use an action called "up" in two different action sets, this function will only ever return one of them and the other will be ignored.

**Returns:** The handle of the specified digital action.

**API Reference:**: [ISteamController->GetDigitalActionHandle](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionHandle)

## GetMotionData
> GetMotionData(hController as integer)
> * _hController_ - The handle of the controller you want to get motion data for.  

Reads and stores the raw motion data for the specified controller so that it can be returned by 
GetMotionDataPosAccelX, GetMotionDataPosAccelY, GetMotionDataPosAccelZ,
GetMotionDataPosRotQuatW, GetMotionDataPosRotQuatX, GetMotionDataPosRotQuatY, GetMotionDataPosRotQuatZ,
GetMotionDataPosRotVelX, GetMotionDataPosRotVelY, and GetMotionDataPosRotVelZ.

**API Reference:**: [ISteamController->GetMotionData](https://partner.steamgames.com/doc/api/ISteamController#GetMotionData), [ISteamController->ControllerMotionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerMotionData_t)

## GetMotionDataPosAccelX
> GetMotionDataPosAccelX() as float

Returns the positional acceleration, x axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Positional acceleration, x axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetMotionDataPosAccelY
> GetMotionDataPosAccelY() as float

Returns the positional acceleration, y axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Positional acceleration, y axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetMotionDataPosAccelZ
> GetMotionDataPosAccelZ() as float

Returns the positional acceleration, z axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Positional acceleration, z axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetMotionDataRotQuatW
> GetMotionDataRotQuatW() as float

Returns the sensor-fused absolute rotation (will drift in heading), w axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Sensor-fused absolute rotation (will drift in heading), w axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetMotionDataRotQuatX
> GetMotionDataRotQuatX() as float

Returns the sensor-fused absolute rotation (will drift in heading), x axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Sensor-fused absolute rotation (will drift in heading), x axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetMotionDataRotQuatY
> GetMotionDataRotQuatY() as float

Returns the sensor-fused absolute rotation (will drift in heading), y axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Sensor-fused absolute rotation (will drift in heading), y axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetMotionDataRotQuatZ
> GetMotionDataRotQuatZ() as float

Returns the sensor-fused absolute rotation (will drift in heading), z axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Sensor-fused absolute rotation (will drift in heading), z axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetMotionDataRotVelX
> GetMotionDataRotVelX() as float

Returns the angular velocity, x axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Angular velocity, x axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetMotionDataRotVelY
> GetMotionDataRotVelY() as float

Returns the angular velocity, y axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Angular velocity, y axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

## GetMotionDataRotVelZ
> GetMotionDataRotVelZ() as float

Returns the angular velocity, z axis of the controller motion data read by the last GetMotionData call.

**NOTE:**
GetMotionData MUST be called in order to populate the value returned by this method.

**Returns:** Angular velocity, z axis.

**API Reference:**: [ISteamController->GetDigitalActionData](https://partner.steamgames.com/doc/api/ISteamController#GetDigitalActionData), [ISteamController->ControllerDigitalActionData_t](https://partner.steamgames.com/doc/api/ISteamController#ControllerDigitalActionData_t)

