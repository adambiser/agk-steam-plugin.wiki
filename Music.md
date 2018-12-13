## IsMusicEnabled
> IsMusicEnabled() as integer

Checks if Steam Music is enabled.

**Returns:** 1 if Steam Music is enabled; otherwise 0.

**API Reference:**: [ISteamMusic->BIsEnabled](https://partner.steamgames.com/doc/api/ISteamMusic#BIsEnabled)

## IsMusicPlaying
> IsMusicPlaying() as integer

Checks if Steam Music is active. This does not necessarily mean that a song is currently playing, it may be paused.

**Returns:** 1 if Steam Music is active; otherwise 0.

**API Reference:**: [ISteamMusic->BIsPlaying](https://partner.steamgames.com/doc/api/ISteamMusic#BIsPlaying)

## GetMusicPlaybackStatus
> GetMusicPlaybackStatus() as integer

Gets the current status of the Steam Music player.

**Returns:** [An AudioPlayback_Status value](https://partner.steamgames.com/doc/api/ISteamMusic#AudioPlayback_Status)

**API Reference:**: [ISteamMusic->GetPlaybackStatus](https://partner.steamgames.com/doc/api/ISteamMusic#GetPlaybackStatus)

## GetMusicVolume
> GetMusicVolume() as float

Gets the current volume of the Steam Music player.

**Returns:** The volume is returned as a percentage between 0.0 and 1.0.

**API Reference:**: [ISteamMusic->GetVolume](https://partner.steamgames.com/doc/api/ISteamMusic#GetVolume)

## SetMusicVolume
> SetMusicVolume(volume as float)
> * _volume_ - The volume percentage to set from 0.0 to 1.0.  

Sets the volume of the Steam Music player.

**API Reference:**: [ISteamMusic->SetVolume](https://partner.steamgames.com/doc/api/ISteamMusic#SetVolume)

## PauseMusic
> PauseMusic()

Pause the Steam Music player.

**API Reference:**: [ISteamMusic->Pause](https://partner.steamgames.com/doc/api/ISteamMusic#Pause)

## PlayMusic
> PlayMusic()

Have the Steam Music player resume playing.

**API Reference:**: [ISteamMusic->Play](https://partner.steamgames.com/doc/api/ISteamMusic#Play)

## PlayNextSong
> PlayNextSong()

Have the Steam Music player skip to the next song.

**API Reference:**: [ISteamMusic->PlayNext](https://partner.steamgames.com/doc/api/ISteamMusic#PlayNext)

## PlayPreviousSong
> PlayPreviousSong()

Have the Steam Music player play the previous song.

**API Reference:**: [ISteamMusic->PlayPrevious](https://partner.steamgames.com/doc/api/ISteamMusic#PlayPrevious)

## HasMusicPlaybackStatusChanged
> HasMusicPlaybackStatusChanged() as integer

Notifies the caller that the music playback status has changed since the last call.

**Returns:** 1 when a change has occurred; otherwise 0.

**API Reference:**: [ISteamMusic->PlaybackStatusHasChanged_t](https://partner.steamgames.com/doc/api/ISteamMusic#PlaybackStatusHasChanged_t)

## HasMusicVolumeChanged
> HasMusicVolumeChanged() as integer

Notifies the caller that the music volume has changed since the last call.

**Returns:** 1 when a change has occurred; otherwise 0.

**API Reference:**: [ISteamMusic->VolumeHasChanged_t](https://partner.steamgames.com/doc/api/ISteamMusic#VolumeHasChanged_t)

