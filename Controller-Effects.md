## SetControllerLEDColor
> SetControllerLEDColor(hController as integer, red as integer, green as integer, blue as integer)
> * _hController_ - The handle of the controller to affect.  
> * _red_ - The red component of the color to set (0-255).  
> * _green_ - The green component of the color to set (0-255).  
> * _blue_ - The blue component of the color to set (0-255).  

Set the controller LED color on supported controllers.

**API Reference:**: [ISteamController->SetLEDColor](https://partner.steamgames.com/doc/api/ISteamController#SetLEDColor), [ISteamController->ESteamControllerLEDFlag](https://partner.steamgames.com/doc/api/ISteamController#ESteamControllerLEDFlag)

## ResetControllerLEDColor
> ResetControllerLEDColor(hController as integer)
> * _hController_ - The handle of the controller to affect.  

Set the controller LED color back to the default (out-of-game) settings.

**API Reference:**: [ISteamController->SetLEDColor](https://partner.steamgames.com/doc/api/ISteamController#SetLEDColor), [ISteamController->ESteamControllerLEDFlag](https://partner.steamgames.com/doc/api/ISteamController#ESteamControllerLEDFlag)

## TriggerControllerHapticPulse
> TriggerControllerHapticPulse(hController as integer, [eTargetPad as integer](https://partner.steamgames.com/doc/api/ISteamController#ESteamControllerPad), duration as integer)
> * _hController_ - The handle of the controller to affect.  
> * _eTargetPad_ - Which haptic touch pad to affect.  
> * _duration_ - Duration of the pulse, in microseconds (1/1,000,000th of a second)  

Triggers a (low-level) haptic pulse on supported controllers.

**NOTES**  
Currently only the VSC supports haptic pulses.  This API call will be ignored for all other controller models.

**API Reference:**: [ISteamController->TriggerHapticPulse](https://partner.steamgames.com/doc/api/ISteamController#TriggerHapticPulse), [ISteamController->ESteamControllerPad](https://partner.steamgames.com/doc/api/ISteamController#ESteamControllerPad)

## TriggerControllerRepeatedHapticPulse
> TriggerControllerRepeatedHapticPulse(hController as integer, [eTargetPad as integer](https://partner.steamgames.com/doc/api/ISteamController#ESteamControllerPad), onDuration as integer, offDuration as integer, repeat as integer)
> * _hController_ - The handle of the controller to affect.  
> * _eTargetPad_ - Which haptic touch pad to affect.  
> * _onDuration_ - Duration of the pulse, in microseconds (1/1,000,000th of a second).  
> * _offDuration_ - Duration of the pause between pulses, in microseconds.  
> * _repeat_ - Number of times to repeat the onDuration / offDuration duty cycle.  

Triggers a repeated haptic pulse on supported controllers.

**NOTES**  
Currently only the VSC supports haptic pulses.  
This API call will be ignored for incompatible controller models.  
This is a more user-friendly function to call than TriggerHapticPulse as it can generate pulse patterns long enough to be actually noticed by the user.

**API Reference:**: [ISteamController->TriggerRepeatedHapticPulse](https://partner.steamgames.com/doc/api/ISteamController#TriggerRepeatedHapticPulse), [ISteamController->ESteamControllerPad](https://partner.steamgames.com/doc/api/ISteamController#ESteamControllerPad)

## TriggerControllerVibration
> TriggerControllerVibration(hController as integer, leftSpeed as integer, rightSpeed as integer)
> * _hController_ - The handle of the controller to affect.  
> * _leftSpeed_ - The period of the left rumble motor's vibration, in microseconds.  
> * _rightSpeed_ - The period of the right rumble motor's vibration, in microseconds.  

Trigger a vibration event on supported controllers.

This API call will be ignored for incompatible controller models.

**API Reference:**: [ISteamController->TriggerVibration](https://partner.steamgames.com/doc/api/ISteamController#TriggerVibration)

