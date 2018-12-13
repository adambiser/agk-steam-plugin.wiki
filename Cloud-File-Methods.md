## CloudFileDelete
> CloudFileDelete(filename as string) as integer
> * _filename_ - The name of the file that will be deleted.  

Deletes a file from the local disk, and propagates that delete to the cloud.

This is meant to be used when a user actively deletes a file. Use FileForget if you want to remove a file from the Steam Cloud but retain it on the users local disk.

When a file has been deleted it can be re-written with FileWrite to reupload it to the Steam Cloud.

**Returns:** 1 if the file exists and has been successfully deleted; otherwise, 0 if the file did not exist.

**API Reference:**: [ISteamRemoteStorage->FileDelete](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileDelete)

## CloudFileExists
> CloudFileExists(filename as string) as integer
> * _filename_ - The name of the file.  

Checks whether the specified file exists.

**Returns:** 1 if the file exists; otherwise, 0.

**API Reference:**: [ISteamRemoteStorage->FileExists](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileExists)

## CloudFileForget
> CloudFileForget(filename as string) as integer
> * _filename_ - The name of the file that will be forgotten.  

Deletes the file from remote storage, but leaves it on the local disk and remains accessible from the API.

When you are out of Cloud space, this can be used to allow calls to FileWrite to keep working without needing to make the user delete files.

How you decide which files to forget are up to you. It could be a simple Least Recently Used (LRU) queue or something more complicated.

Requiring the user to manage their Cloud-ized files for a game, while is possible to do, it is never recommended.
For instance, "Which file would you like to delete so that you may store this new one?" removes a significant advantage of using the Cloud in the first place: its transparency.

Once a file has been deleted or forgotten, calling FileWrite will resynchronize it in the Cloud. Rewriting a forgotten file is the only way to make it persisted again.

**Returns:** 1 if the file exists and has been successfully forgotten; otherwise, 0.

**API Reference:**: [ISteamRemoteStorage->FileForget](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileForget)

## CloudFilePersisted
> CloudFilePersisted(filename as string) as integer
> * _filename_ - The name of the file.  

Checks if a specific file is persisted in the steam cloud.

**Returns:** 1 if the file exists and the file is persisted in the Steam Cloud.
0 if FileForget was called on it and is only available locally.

**API Reference:**: [ISteamRemoteStorage->FilePersisted](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FilePersisted)

## CloudFileRead
> CloudFileRead(filename as string) as integer
> * _filename_ - The name of the file to read from.  

Opens a binary file, reads the contents of the file into a memblock, and then closes the file.

**NOTE:** This is a synchronous call and as such is a will block your calling thread on the disk IO, and will also block the SteamAPI, 
which can cause other threads in your application to block. To avoid "hitching" due to a busy disk on the client machine using FileReadAsync, 
the asynchronous version of this API is recommended.

**Returns:** A memblock ID containing the data read from the file.
Returns 0 if the file doesn't exist or the read fails.

**API Reference:**: [ISteamRemoteStorage->FileRead](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileRead)

## CloudFileReadAsync
> CloudFileReadAsync(filename as string, offset as integer, length as integer) as integer
> * _filename_ - The name of the file to read from.  
> * _offset_ - The offset in bytes into the file where the read will start from. 0 if you're reading the whole file in one chunk.  
> * _length_ - The amount of bytes to read starting from nOffset.  

Starts an asynchronous read from a file.

The offset and amount to read should be valid for the size of the file, as indicated by GetCloudFileSize.

Check GetCloudFileReadAsyncCallbackState to see when the callback completes.

**Returns:** 1 if the request succeeds; otherwise 0.

**API Reference:**: [ISteamRemoteStorage->FileReadAsync](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileReadAsync), [ISteamRemoteStorage->RemoteStorageFileReadAsyncComplete_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageFileReadAsyncComplete_t)

## GetCloudFileReadAsyncCallbackState
> GetCloudFileReadAsyncCallbackState(filename as string) as integer
> * _filename_ - The name of the file read from.  

Returns the state of the RemoteStorageFileReadAsyncComplete_t callback.

**Returns:** [A callback state.](Callbacks-and-Call-Results#states)

**API Reference:**: [ISteamRemoteStorage->RemoteStorageFileReadAsyncComplete_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageFileReadAsyncComplete_t)

## GetCloudFileReadAsyncResult
> GetCloudFileReadAsyncResult(filename as string) as integer
> * _filename_ - The name of the file read from.  

Returns the result of the CloudFileReadAsync callback operation.

**Returns:** The result of the operation.

**API Reference:**: [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult)

## GetCloudFileReadAsyncMemblock
> GetCloudFileReadAsyncMemblock(filename as string) as integer
> * _filename_ - The name of the file read from.  

Returns a memblock of the data returned by the CloudFileReadAsync callback operation.

**Returns:** A memblock ID.

**API Reference:**: [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult)

## CloudFileWrite
> CloudFileWrite(filename as string, memblockID as integer) as integer
> * _filename_ - The name of the file to write to.  
> * _memblockID_ - A memblock of data to write to the file.  

Creates a new file, writes the memblock to the file, and then closes the file. If the target file already exists, it is overwritten.

**NOTE:** This is a synchronous call and as such is a will block your calling thread on the disk IO, and will also block the SteamAPI, 
which can cause other threads in your application to block. To avoid "hitching" due to a busy disk on the client machine using FileWriteAsync, 
the asynchronous version of this API is recommended.

**Returns:** 1 if the write was successful.

Otherwise, 0 under the following conditions:
* The file you're trying to write is larger than 100MiB as defined by k_unMaxCloudFileChunkSize.
* The memblock is empty.
* You tried to write to an invalid path or filename.
* The current user's Steam Cloud storage quota has been exceeded. They may have run out of space, or have too many files.
* Steam could not write to the disk, the location might be read-only.

**API Reference:**: [ISteamRemoteStorage->FileWrite](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileWrite)

## CloudFileWriteAsync
> CloudFileWriteAsync(filename as string, memblockID as integer) as integer
> * _filename_ - The name of the file to write to.  
> * _memblockID_ - The memblock containing the data to write to the file.  

Creates a new file and asynchronously writes the raw byte data to the Steam Cloud, and then closes the file. If the target file already exists, it is overwritten.

Check GetCloudFileWriteAsyncCallbackState to see when the callback completes.

**Returns:** 1 if the request succeeds; otherwise 0.

**API Reference:**: [ISteamRemoteStorage->FileWriteAsync](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#FileWriteAsync), [ISteamRemoteStorage->RemoteStorageFileWriteAsyncComplete_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageFileWriteAsyncComplete_t)

## GetCloudFileWriteAsyncCallbackState
> GetCloudFileWriteAsyncCallbackState(filename as string) as integer
> * _filename_ - The name of the file to write to.  

Returns the state of the RemoteStorageFileWriteAsyncComplete_t callback.

**Returns:** [A callback state.](Callbacks-and-Call-Results#states)

**API Reference:**: [ISteamRemoteStorage->RemoteStorageFileWriteAsyncComplete_t](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#RemoteStorageFileWriteAsyncComplete_t)

## GetCloudFileWriteAsyncResult
> GetCloudFileWriteAsyncResult(filename as string) as integer
> * _filename_ - The name of the file to write to.  

Returns the result of the CloudFileWriteAsync callback operation.

**Returns:** The result of the operation.

**API Reference:**: [EResult](https://partner.steamgames.com/doc/api/steam_api#EResult)

## GetCloudFileSize
> GetCloudFileSize(filename as string) as integer
> * _filename_ - 	The name of the file.  

Gets the specified files size in bytes.

**Returns:** The size of the file in bytes. Returns 0 if the file does not exist.

**API Reference:**: [ISteamRemoteStorage->GetFileSize](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileSize)

## GetCloudFileTimestamp
> GetCloudFileTimestamp(filename as string) as integer
> * _filename_ - The name of the file.  

Gets the specified file's last modified timestamp in Unix epoch format (seconds since Jan 1st 1970).

**Returns:** The last modified timestamp in Unix epoch format.

**API Reference:**: [ISteamRemoteStorage->GetFileTimestamp](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetFileTimestamp)

## GetCloudFileSyncPlatforms
> GetCloudFileSyncPlatforms(filename as string) as integer
> * _filename_ - The name of the file.  

Obtains the platforms that the specified file will syncronize to.

**Returns:** Bitfield containing the platforms that the file was set to with SetSyncPlatforms.

**API Reference:**: [ISteamRemoteStorage->GetSyncPlatforms](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#GetSyncPlatforms), [ISteamRemoteStorage->ERemoteStoragePlatform](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#ERemoteStoragePlatform)

## SetCloudFileSyncPlatforms
> SetCloudFileSyncPlatforms(filename as string, [eRemoteStoragePlatform as integer](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#ERemoteStoragePlatform)) as integer
> * _filename_ - The name of the file.  
> * _eRemoteStoragePlatform_ - The platforms that the file will be syncronized to.  

Allows you to specify which operating systems a file will be synchronized to.

Use this if you have a multiplatform game but have data which is incompatible between platforms.

Files default to k_ERemoteStoragePlatformAll when they are first created. You can use the bitwise OR operator to specify multiple platforms.

**Returns:** 1 if the file exists, otherwise 0.

**API Reference:**: [ISteamRemoteStorage->SetSyncPlatforms](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#SetSyncPlatforms), [ISteamRemoteStorage->ERemoteStoragePlatform](https://partner.steamgames.com/doc/api/ISteamRemoteStorage#ERemoteStoragePlatform)

