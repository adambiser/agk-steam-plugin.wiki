# ActivateGameOverlay
Activates the Steam Overlay to a specific dialog.
### Parameters
* string: _pchDialog_ - The dialog to open. Valid options are: "friends", "community", "players", "settings", "officialgamegroup", "stats", "achievements".
### API Reference
* [ISteamFriends->ActivateGameOverlay](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlay)

# ActivateGameOverlayInviteDialog
Activates the Steam Overlay to open the invite dialog. Invitations sent from this dialog will be for the provided lobby.
### Parameters
* integer: _hLobbySteamID_ - The lobby SteamID handle.
### API Reference
* [ISteamFriends->ActivateGameOverlayInviteDialog](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayInviteDialog)

# ActivateGameOverlayToStore
Activates the Steam Overlay to the Steam store page for the provided app.
### Parameters
* integer: _appID_ - The appid to open. 0 to open the front page of the Steam store.
* integer: _flag_ - An [EOverlayToStoreFlag](https://partner.steamgames.com/doc/api/ISteamFriends#EOverlayToStoreFlag) value.
### API Reference
* [ISteamFriends->ActivateGameOverlayToStore](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToStore)

# ActivateGameOverlayToUser
Activates Steam Overlay to a specific dialog.
### Parameters
* string: _pchDialog_ - The dialog to open. Valid options are: "steamid", "chat", "jointrade", "stats", "achievements", "friendadd", "friendremove", "friendrequestaccept", "friendrequestignore".
* int: _hSteamID_ - The user SteamdID handle.
### API Reference
* [ISteamFriends->ActivateGameOverlayToUser](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToUser)

# ActivateGameOverlayToWebPage
Activates Steam Overlay web browser directly to the specified URL.
### Parameters
* string: _url_ - The URL to show.
### API Reference
* [ISteamFriends->ActivateGameOverlayToWebPage](https://partner.steamgames.com/doc/api/ISteamFriends#ActivateGameOverlayToWebPage)