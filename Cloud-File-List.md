## GetCloudFileCount
> GetCloudFileCount() as integer

Gets the total number of local files synchronized by Steam Cloud.

**Returns:** The number of files present for the current user, including files in subfolders.

**API Reference:**: [ISteamRemoteStorage->GetFileCount](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileCount)

## GetCloudFileName
> GetCloudFileName(index as integer) as string
> * _index_ - The index of the file, this should be between 0 and GetFileCount.  

Gets the file name at the given index

**Returns:** The name of the file at the given index.  An empty string if the file doesn't exist.

**API Reference:**: [ISteamRemoteStorage->GetFileCount](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileCount), [ISteamRemoteStorage->GetFileNameAndSize](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileNameAndSize)

## GetCloudFileListJSON
> GetCloudFileListJSON() as string

Gets the name and size of all local files synchronized by Steam Cloud.

**Returns:** A JSON string with the file information. (See steam_constants.agc)
```
Type CloudFileInfo_t
	Name as string		// The file name.
	Size as integer		// The size of the file.
EndType
```

**API Reference:**: [ISteamRemoteStorage->GetFileCount](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileCount), [ISteamRemoteStorage->GetFileNameAndSize](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileNameAndSize)

