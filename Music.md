# IsMusicEnabled
**Syntax:**<br>
IsMusicEnabled() as integer
<br>**Description:**<br>
Checks if Steam Music is enabled.
<br>**Returns:**<br>
1 if Steam Music is enabled; otherwise 0.
<br>**API Reference:**<br>
[ISteamMusic->BIsEnabled](https://partner.steamgames.com/doc/api/ISteamMusic#BIsEnabled)

# IsMusicPlaying
**Syntax:**<br>
IsMusicPlaying() as integer
<br>**Description:**<br>
Checks if Steam Music is active. This does not necessarily a song is currently playing, it may be paused.
<br>**Returns:**<br>
1 if Steam Music is active; otherwise 0.
<br>**API Reference:**<br>
[ISteamMusic->BIsPlaying](https://partner.steamgames.com/doc/api/ISteamMusic#BIsPlaying)

# GetMusicPlaybackStatus
**Syntax:**<br>
GetMusicPlaybackStatus() as integer
<br>**Description:**<br>
Gets the current status of the Steam Music player.
<br>**Returns:**<br>
[An AudioPlayback_Status value](https://partner.steamgames.com/doc/api/ISteamMusic#AudioPlayback_Status)
<br>**API Reference:**<br>
[ISteamMusic->GetPlaybackStatus](https://partner.steamgames.com/doc/api/ISteamMusic#GetPlaybackStatus)

# GetMusicVolume
**Syntax:**<br>
GetMusicVolume() as float
<br>**Description:**<br>
Gets the current volume of the Steam Music player.
<br>**Returns:**<br>
The volume is returned as a percentage between 0.0 and 1.0.
<br>**API Reference:**<br>
[ISteamMusic->GetVolume](https://partner.steamgames.com/doc/api/ISteamMusic#GetVolume)

# PauseMusic
**Syntax:**<br>
PauseMusic()
<br>**Description:**<br>
Pause the Steam Music player.
<br>**API Reference:**<br>
[ISteamMusic->Pause](https://partner.steamgames.com/doc/api/ISteamMusic#Pause)

# PlayMusic
**Syntax:**<br>
PlayMusic()
<br>**Description:**<br>
Have the Steam Music player resume playing.
<br>**API Reference:**<br>
[ISteamMusic->Play](https://partner.steamgames.com/doc/api/ISteamMusic#Play)

# PlayNextSong
**Syntax:**<br>
PlayNextSong()
<br>**Description:**<br>
Have the Steam Music player skip to the next song.
<br>**API Reference:**<br>
[ISteamMusic->PlayNext](https://partner.steamgames.com/doc/api/ISteamMusic#PlayNext)

# PlayPreviousSong
**Syntax:**<br>
PlayPreviousSong()
<br>**Description:**<br>
Have the Steam Music player play the previous song.
<br>**API Reference:**<br>
[ISteamMusic->PlayPrevious](https://partner.steamgames.com/doc/api/ISteamMusic#PlayPrevious)

# SetMusicVolume
**Syntax:**<br>
SetMusicVolume(volume as float)
<br>**Description:**<br>
Sets the volume of the Steam Music player. The volume is a percentage from 0.0 to 1.0.
<br>**API Reference:**<br>
[ISteamMusic->SetVolume](https://partner.steamgames.com/doc/api/ISteamMusic#SetVolume)

# HasMusicPlaybackStatusChanged
**Syntax:**<br>
HasMusicPlaybackStatusChanged() as integer
<br>**Description:**<br>
Notifies the caller that the music playback status has changed since the last call.
<br>**Returns:**<br>
1 when a change has occurred; otherwise 0.

# HasMusicVolumeChanged
**Syntax:**<br>
HasMusicVolumeChanged() as integer
<br>**Description:**<br>
Notifies the caller that the music volume has changed since the last call.
<br>**Returns:**<br>
1 when a change has occurred; otherwise 0.
