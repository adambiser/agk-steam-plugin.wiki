**Note:**  
I don't own a VR device and don't have the SteamVR Tool installed.  I don't know if these commands are useful for those who do, but they are here for completeness.

# IsSteamRunningInVR
**Syntax:**<br>
IsSteamRunningInVR() as integer
<br>**Description:**<br>
Checks if Steam is running in VR mode.
<br>**Returns:**<br>
1 when Steam is running in VR mode; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->IsSteamRunningInVR](https://partner.steamgames.com/doc/api/ISteamUtils#IsSteamRunningInVR)

# StartVRDashboard
**Syntax:**<br>
StartVRDashboard()
<br>**Description:**<br>
Asks Steam to create and render the OpenVR dashboard.
<br>**API Reference:**<br>
[ISteamUtils->StartVRDashboard](https://partner.steamgames.com/doc/api/ISteamUtils#StartVRDashboard)

# SetVRHeadsetStreamingEnabled
**Syntax:**<br>
SetVRHeadsetStreamingEnabled(enabled as integer)
<br>**Description:**<br>
Set whether the HMD content will be streamed via Steam In-Home Streaming.

See API reference for further information.
<br>**API Reference:**<br>
[ISteamUtils->SetVRHeadsetStreamingEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#SetVRHeadsetStreamingEnabled)

# IsVRHeadsetStreamingEnabled
**Syntax:**<br>
IsVRHeadsetStreamingEnabled() as integer
<br>**Description:**<br>
Checks if the HMD view will be streamed via Steam In-Home Streaming.

See API reference for further information.
<br>**Returns:**<br>
1 if streaming is enabled; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->IsVRHeadsetStreamingEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#IsVRHeadsetStreamingEnabled)
