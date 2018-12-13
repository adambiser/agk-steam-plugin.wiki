**Note:**  
I don't own a VR device and don't have the SteamVR Tool installed.  I don't know if these commands are useful for those who do, but they are here for completeness.

## IsSteamRunningInVR
> IsSteamRunningInVR() as integer

Checks if Steam is running in VR mode.

**Returns:** 1 when Steam is running in VR mode; otherwise 0.

**API Reference:**: [ISteamUtils->IsSteamRunningInVR](https://partner.steamgames.com/doc/api/ISteamUtils#IsSteamRunningInVR)

## StartVRDashboard
> StartVRDashboard()

Asks Steam to create and render the OpenVR dashboard.

**API Reference:**: [ISteamUtils->StartVRDashboard](https://partner.steamgames.com/doc/api/ISteamUtils#StartVRDashboard)

## SetVRHeadsetStreamingEnabled
> SetVRHeadsetStreamingEnabled(enabled as integer)
> * _enabled_ - Turns VR HMD Streaming on (1) or off (0).  

Set whether the HMD content will be streamed via Steam In-Home Streaming.

See API reference for further information.

**API Reference:**: [ISteamUtils->SetVRHeadsetStreamingEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#SetVRHeadsetStreamingEnabled)

## IsVRHeadsetStreamingEnabled
> IsVRHeadsetStreamingEnabled() as integer

Checks if the HMD view will be streamed via Steam In-Home Streaming.

See API reference for further information.

**Returns:** 1 if streaming is enabled; otherwise 0.

**API Reference:**: [ISteamUtils->IsVRHeadsetStreamingEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#IsVRHeadsetStreamingEnabled)

