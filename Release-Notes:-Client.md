# 3.3.0-beta1 
**01/24/2017**

**New**: _Streaming video support_. Video files will now start playing within seconds and allow users to skip back/ahead in playback.  

**New**: _Improvements to cache performance and consumption_. When reading cloud-based files, Kumo has historically downloaded the entire file to the local disk cache, even when the OS only wanted to read a small portion of the file. Kumo now downloads cloud-based files in small chunks to satisfy the needs of the OS. This significantly reduces the disk footprint of the client and improves system responsiveness when working with larger files.  

**New**: _Configurable disk cache size_. Administrators can now set limits on the amount of local disk cache the client is allowed to consume. This setting can be found in _client.exe.config_ as `maxCacheSizeInBytes`. The default value is 1GB. When the cache limit is reached, the client will remove the least-recently accessed data to free up space. Note that, in order to provide a good user experience the client may decide to temporarily ignore this limit. It will _not_ remove cached data that:
* was accessed by the user/OS within the last 3 minutes; and/or
* has been written locally but not yet saved to the cloud.

**New**: _Resumeable uploads_. All storage services except Box now support resumeable, 'chunked' uploads. This provides a better user experience when errors occur during the upload of large files. A failure of any one chunk will result in the retry of only that particular chunk, rather than the entire file.

**New**: _Preservation of client-side modification times_. All storage services except OneDrive for Business (Office 365) now preserve client-side file creation and modification times. Files copied from the local filesystem to the cloud will now display the same created/modified times as their local counterparts. This is beneficial for users wishing to use Kumo to migrate data from local storage to the cloud.

**Updated**: _Box accelerator nodes_. Box has deployed a series of upload accelerator services around the world. Kumo now takes advantage of these accelerators when uploading files.

**Updated**: _API updates_. Kumo now supports Dropbox API v2, and the unified OneDrive API platform.

**Updated**: _Diagnostic tests_. Diagnostic tests have been updated to improve MS Word/Excel/PowerPoint validation, as well as validation of the caching layer. To invoke a diagnostic test, run `client.exe /test:"<name_of_drive>"` from a command prompt.
