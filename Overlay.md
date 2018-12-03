# IsGameOverlayActive
**Syntax:**<br>
IsGameOverlayActive() as integer
<br>**Description:**<br>
Gets whether the Steam Overlay has been activated or deactivated.
<br>**Returns:**<br>
1 when the Steam overlay is active and 0 when it is not.

# ActivateGameOverlay
**Syntax:**<br>
ActivateGameOverlay(pchDialog as string)
<br>**Description:**<br>
Activates the Steam Overlay to a specific dialog.  
pchDialog can be: "friends", "community", "players", "settings", "officialgamegroup", "stats", "achievements".
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlay](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlay)

# ActivateGameOverlayInviteDialog
**Syntax:**<br>
ActivateGameOverlayInviteDialog(hLobbySteamID as integer)
<br>**Description:**<br>
Activates the Steam Overlay to open the invite dialog. Invitations sent from this dialog will be for the provided lobby.
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayInviteDialog](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayInviteDialog)

# ActivateGameOverlayToStore
**Syntax:**<br>
ActivateGameOverlayToStore(appID as integer, [flag as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EOverlayToStoreFlag))
<br>**Description:**<br>
Activates the Steam Overlay to the Steam store page for the provided app.
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayToStore](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToStore)

# ActivateGameOverlayToUser
**Syntax:**<br>
ActivateGameOverlayToUser(pchDialog as string, hSteamID as integer)
<br>**Description:**<br>
Activates Steam Overlay to a specific dialog.  
pchDialog can be: "steamid", "chat", "jointrade", "stats", "achievements", "friendadd", "friendremove", "friendrequestaccept", "friendrequestignore".
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayToUser](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToUser)

# ActivateGameOverlayToWebPage
**Syntax:**<br>
ActivateGameOverlayToWebPage(url as string)
<br>**Description:**<br>
Activates Steam Overlay web browser directly to the specified URL.
<br>**API Reference:**<br>
[ISteamFriends->ActivateGameOverlayToWebPage](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToWebPage)

# IsOverlayEnabled
**Syntax:**<br>
IsOverlayEnabled() as integer
<br>**Description:**<br>
Checks if the Steam Overlay is running & the user can access it.

The overlay process could take a few seconds to start & hook the game process, so this function will initially return false while the overlay is loading.
<br>**Returns:**<br>
1 when the overlay is enabled; otherwise 0.
<br>**API Reference:**<br>
[ISteamUtils->IsOverlayEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#IsOverlayEnabled)

# SetOverlayNotificationInset
**Syntax:**<br>
SetOverlayNotificationInset(horizontalInset as integer, verticalInset as integer)
<br>**Description:**<br>
Sets the inset of the overlay notification from the corner specified by SetOverlayNotificationPosition.
<br>**API Reference:**<br>
[ISteamUtils->SetOverlayNotificationInset](https://partner.steamgames.com/doc/api/ISteamUtils#SetOverlayNotificationInset)

# SetOverlayNotificationPosition
**Syntax:**<br>
SetOverlayNotificationPosition([eNotificationPosition as integer](https://partner.steamgames.com/doc/api/steam_api#ENotificationPosition))
<br>**Description:**<br>
Sets which corner the Steam overlay notification popup should display itself in.
<br>**API Reference:**<br>
[ISteamUtils->SetOverlayNotificationPosition](https://partner.steamgames.com/doc/api/ISteamUtils#SetOverlayNotificationPosition)