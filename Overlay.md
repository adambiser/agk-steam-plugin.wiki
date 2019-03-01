## IsOverlayEnabled
> IsOverlayEnabled() as integer

Checks if the Steam Overlay is running and the user can access it.

The overlay process could take a few seconds to start and hook the game process, so this function will initially return 0 while the overlay is loading.

**Returns:** 1 when the overlay is enabled; otherwise 0.

**API Reference:**: [ISteamUtils->IsOverlayEnabled](https://partner.steamgames.com/doc/api/ISteamUtils#IsOverlayEnabled)

## IsGameOverlayActive
> IsGameOverlayActive() as integer

Gets whether the Steam Overlay has been activated or deactivated.

**Returns:** 1 when the Steam overlay is active and 0 when it is not.

**API Reference:**: [ISteamFriends->GameOverlayActivated_t](https://partner.steamgames.com/doc/api/ISteamFriends#GameOverlayActivated_t)

## ActivateGameOverlay
> ActivateGameOverlay(dialogName as string)
> * _dialogName_ - The dialog to open. Valid options are: "friends", "community", "players", "settings", "officialgamegroup", "stats", "achievements".  

Activates the Steam Overlay to a specific dialog.

**API Reference:**: [ISteamFriends->ActivateGameOverlay](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlay)

## ActivateGameOverlayInviteDialog
> ActivateGameOverlayInviteDialog(hLobbySteamID as integer)
> * _hLobbySteamID_ - The Steam ID handle of the lobby that selected users will be invited to.  

Activates the Steam Overlay to open the invite dialog. Invitations sent from this dialog will be for the provided lobby.

**API Reference:**: [ISteamFriends->ActivateGameOverlayInviteDialog](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayInviteDialog)

## ActivateGameOverlayToStore
> ActivateGameOverlayToStore(appID as integer, [flag as integer](https://partner.steamgames.com/doc/api/ISteamFriends#EOverlayToStoreFlag))
> * _appID_ - The app ID to show the store page of or 0 for the front page of the Steam store.  
> * _flag_ - Flags to modify the behavior when the page opens.  

Activates the Steam Overlay to the Steam store page for the provided app.

**API Reference:**: [ISteamFriends->EOverlayToStoreFlag](https://partner.steamgames.com/doc/api/ISteamFriends#EOverlayToStoreFlag)

## ActivateGameOverlayToUser
> ActivateGameOverlayToUser(dialogName as string, hSteamID as integer)
> * _dialogName_ - The dialog to open. Valid options are: "steamid", "chat", "jointrade", "stats", "achievements", "friendadd", "friendremove", "friendrequestaccept", "friendrequestignore".  
> * _hSteamID_ - The Steam ID handle of the context to open this dialog to.  

Activates Steam Overlay to a specific dialog.

**API Reference:**: [ISteamFriends->ActivateGameOverlayToUser](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToUser)

## ActivateGameOverlayToWebPage
> ActivateGameOverlayToWebPage(url as string)
> * _url_ - The webpage to open. (A fully qualified address with the protocol is required.)  

Activates Steam Overlay web browser directly to the specified URL.

**API Reference:**: [ISteamFriends->ActivateGameOverlayToWebPage](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToWebPage)

## ActivateGameOverlayToWebPageModal
> ActivateGameOverlayToWebPageModal(url as string)
> * _url_ - The webpage to open. (A fully qualified address with the protocol is required.)  

Activates Steam Overlay web browser directly to the specified URL.
The browser will be opened in a special overlay configuration which hides all other windows that the user has open in the overlay.

**API Reference:**: [ISteamFriends->ActivateGameOverlayToWebPage](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToWebPage)

## SetOverlayNotificationInset
> SetOverlayNotificationInset(horizontalInset as integer, verticalInset as integer)
> * _horizontalInset_ - The horizontal (left-right) distance in pixels from the corner.  
> * _verticalInset_ - The vertical (up-down) distance in pixels from the corner.  

Sets the inset of the overlay notification from the corner specified by SetOverlayNotificationPosition.

**API Reference:**: [ISteamUtils->SetOverlayNotificationInset](https://partner.steamgames.com/doc/api/ISteamUtils#SetOverlayNotificationInset)

## SetOverlayNotificationPosition
> SetOverlayNotificationPosition([eNotificationPosition as integer](https://partner.steamgames.com/doc/api/steam_api#ENotificationPosition))
> * _eNotificationPosition_ - The notification popup position.  

Sets which corner the Steam overlay notification popup should display itself in.

This position is per-game and is reset each launch.

**API Reference:**: [ISteamUtils->SetOverlayNotificationPosition](https://partner.steamgames.com/doc/api/ISteamUtils#SetOverlayNotificationPosition), [ENotificationPosition](https://partner.steamgames.com/doc/api/steam_api#ENotificationPosition)

