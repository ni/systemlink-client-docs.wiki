<a name='assembly'></a>
# NationalInstruments.SystemLink.Clients.File

## Contents

- [FileUploader](#T-NationalInstruments-SystemLink-Clients-File-FileUploader 'NationalInstruments.SystemLink.Clients.File.FileUploader')
  - [#ctor()](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-#ctor 'NationalInstruments.SystemLink.Clients.File.FileUploader.#ctor')
  - [#ctor(configuration)](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-#ctor-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration- 'NationalInstruments.SystemLink.Clients.File.FileUploader.#ctor(NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration)')
  - [UploadFile(path)](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFile-System-String- 'NationalInstruments.SystemLink.Clients.File.FileUploader.UploadFile(System.String)')
  - [UploadFile(path,properties)](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFile-System-String,System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.File.FileUploader.UploadFile(System.String,System.Collections.Generic.IDictionary{System.String,System.String})')
  - [UploadFile(stream,name)](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFile-System-IO-Stream,System-String- 'NationalInstruments.SystemLink.Clients.File.FileUploader.UploadFile(System.IO.Stream,System.String)')
  - [UploadFile(stream,name,properties)](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFile-System-IO-Stream,System-String,System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.File.FileUploader.UploadFile(System.IO.Stream,System.String,System.Collections.Generic.IDictionary{System.String,System.String})')
  - [UploadFileAsync(path)](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFileAsync-System-String- 'NationalInstruments.SystemLink.Clients.File.FileUploader.UploadFileAsync(System.String)')
  - [UploadFileAsync(path,properties)](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFileAsync-System-String,System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.File.FileUploader.UploadFileAsync(System.String,System.Collections.Generic.IDictionary{System.String,System.String})')
  - [UploadFileAsync(stream,name)](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFileAsync-System-IO-Stream,System-String- 'NationalInstruments.SystemLink.Clients.File.FileUploader.UploadFileAsync(System.IO.Stream,System.String)')
  - [UploadFileAsync(stream,name,properties)](#M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFileAsync-System-IO-Stream,System-String,System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.File.FileUploader.UploadFileAsync(System.IO.Stream,System.String,System.Collections.Generic.IDictionary{System.String,System.String})')
- [IFileUploader](#T-NationalInstruments-SystemLink-Clients-File-IFileUploader 'NationalInstruments.SystemLink.Clients.File.IFileUploader')
  - [UploadFile(path)](#M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFile-System-String- 'NationalInstruments.SystemLink.Clients.File.IFileUploader.UploadFile(System.String)')
  - [UploadFile(path,properties)](#M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFile-System-String,System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.File.IFileUploader.UploadFile(System.String,System.Collections.Generic.IDictionary{System.String,System.String})')
  - [UploadFile(stream,name)](#M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFile-System-IO-Stream,System-String- 'NationalInstruments.SystemLink.Clients.File.IFileUploader.UploadFile(System.IO.Stream,System.String)')
  - [UploadFile(stream,name,properties)](#M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFile-System-IO-Stream,System-String,System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.File.IFileUploader.UploadFile(System.IO.Stream,System.String,System.Collections.Generic.IDictionary{System.String,System.String})')
  - [UploadFileAsync(path)](#M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFileAsync-System-String- 'NationalInstruments.SystemLink.Clients.File.IFileUploader.UploadFileAsync(System.String)')
  - [UploadFileAsync(path,properties)](#M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFileAsync-System-String,System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.File.IFileUploader.UploadFileAsync(System.String,System.Collections.Generic.IDictionary{System.String,System.String})')
  - [UploadFileAsync(stream,name)](#M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFileAsync-System-IO-Stream,System-String- 'NationalInstruments.SystemLink.Clients.File.IFileUploader.UploadFileAsync(System.IO.Stream,System.String)')
  - [UploadFileAsync(stream,name,properties)](#M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFileAsync-System-IO-Stream,System-String,System-Collections-Generic-IDictionary{System-String,System-String}- 'NationalInstruments.SystemLink.Clients.File.IFileUploader.UploadFileAsync(System.IO.Stream,System.String,System.Collections.Generic.IDictionary{System.String,System.String})')

<a name='T-NationalInstruments-SystemLink-Clients-File-FileUploader'></a>
## FileUploader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.File

##### Summary

Uploads files to SystemLink.

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new file uploader which will communicate over HTTP using the configuration provided by SystemLink Client.
The system must be either be registered to a SystemLink Server, or it must be a SystemLink server itself.

##### Parameters

This constructor has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the current system cannot communicate with a SystemLink Server,
or if the configuration provided by SystemLink Client cannot be found. |

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-#ctor-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-'></a>
### #ctor(configuration) `constructor`

##### Summary

Initializes a new file uploader which will communicate over HTTP using the configuration provided by `configuration`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| configuration | [NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration') | Specifies the web server, authentication, and metadata to use for communication. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `configuration` is null. |

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFile-System-String-'></a>
### UploadFile(path) `method`

##### Summary

Uploads a file to SystemLink.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The absolute path of the file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.UnauthorizedAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UnauthorizedAccessException 'System.UnauthorizedAccessException') | if the operating system denies access to `path`. |
| [System.IO.PathTooLongException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.PathTooLongException 'System.IO.PathTooLongException') | if `path` is longer than the system-defined maximum length. |
| [System.IO.DirectoryNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryNotFoundException 'System.IO.DirectoryNotFoundException') | if `path` contains a directory that cannot be found. |
| [System.IO.FileNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileNotFoundException 'System.IO.FileNotFoundException') | if the file at `path` cannot be found. |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | if `path` does not support the read operation. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if `path` cannot be accessed for any reason. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFile-System-String,System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### UploadFile(path,properties) `method`

##### Summary

Uploads a file to SystemLink with metadata.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The absolute path of the file. |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | A set of user-customizable queryable key-value-pairs attached to this file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.UnauthorizedAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UnauthorizedAccessException 'System.UnauthorizedAccessException') | if the operating system denies access to `path`. |
| [System.IO.PathTooLongException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.PathTooLongException 'System.IO.PathTooLongException') | if `path` is longer than the system-defined maximum length. |
| [System.IO.DirectoryNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryNotFoundException 'System.IO.DirectoryNotFoundException') | if `path` contains a directory that cannot be found. |
| [System.IO.FileNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileNotFoundException 'System.IO.FileNotFoundException') | if the file at `path` cannot be found. |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | if `path` does not support the read operation. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if `path` cannot be accessed for any reason. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFile-System-IO-Stream,System-String-'></a>
### UploadFile(stream,name) `method`

##### Summary

Uploads stream data to SystemLink as a file.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | A stream of data to upload. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `stream` or `name` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `stream` does not support the read operation. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if an error occurrs when reading `stream`. |

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFile-System-IO-Stream,System-String,System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### UploadFile(stream,name,properties) `method`

##### Summary

Uploads stream data to SystemLink as a file, with metadata.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | A stream of data to upload. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file. |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | A set of user-customizable queryable key-value-pairs attached to this file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `stream` or `name` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `stream` does not support the read operation. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if an error occurrs when reading `stream`. |

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFileAsync-System-String-'></a>
### UploadFileAsync(path) `method`

##### Summary

Asynchronously uploads a file to SystemLink.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The absolute path of the file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.UnauthorizedAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UnauthorizedAccessException 'System.UnauthorizedAccessException') | if the operating system denies access to `path`. |
| [System.IO.PathTooLongException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.PathTooLongException 'System.IO.PathTooLongException') | if `path` is longer than the system-defined maximum length. |
| [System.IO.DirectoryNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryNotFoundException 'System.IO.DirectoryNotFoundException') | if `path` contains a directory that cannot be found. |
| [System.IO.FileNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileNotFoundException 'System.IO.FileNotFoundException') | if the file at `path` cannot be found. |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | if `path` does not support the read operation. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if `path` cannot be accessed for any reason. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFileAsync-System-String,System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### UploadFileAsync(path,properties) `method`

##### Summary

Asynchronously uploads a file to SystemLink with metadata.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The absolute path of the file. |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | A set of user-customizable queryable key-value-pairs attached to this file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.UnauthorizedAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UnauthorizedAccessException 'System.UnauthorizedAccessException') | if the operating system denies access to `path`. |
| [System.IO.PathTooLongException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.PathTooLongException 'System.IO.PathTooLongException') | if `path` is longer than the system-defined maximum length. |
| [System.IO.DirectoryNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryNotFoundException 'System.IO.DirectoryNotFoundException') | if `path` contains a directory that cannot be found. |
| [System.IO.FileNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileNotFoundException 'System.IO.FileNotFoundException') | if the file at `path` cannot be found. |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | if `path` does not support the read operation. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if `path` cannot be accessed for any reason. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFileAsync-System-IO-Stream,System-String-'></a>
### UploadFileAsync(stream,name) `method`

##### Summary

Asynchronously uploads stream data to SystemLink as a file.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | A stream of data to upload. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `stream` or `name` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `stream` does not support the read operation. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if an error occurrs when reading `stream`. |

<a name='M-NationalInstruments-SystemLink-Clients-File-FileUploader-UploadFileAsync-System-IO-Stream,System-String,System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### UploadFileAsync(stream,name,properties) `method`

##### Summary

Asynchronously uploads stream data to SystemLink as a file, with metadata.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | A stream of data to upload. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file. |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | A set of user-customizable queryable key-value-pairs attached to this file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `stream` or `name` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `stream` does not support the read operation. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if an error occurrs when reading `stream`. |

<a name='T-NationalInstruments-SystemLink-Clients-File-IFileUploader'></a>
## IFileUploader `type`

##### Namespace

NationalInstruments.SystemLink.Clients.File

##### Summary

Uploads files to SystemLink.

<a name='M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFile-System-String-'></a>
### UploadFile(path) `method`

##### Summary

Uploads a file to SystemLink.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The absolute path of the file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.UnauthorizedAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UnauthorizedAccessException 'System.UnauthorizedAccessException') | if the operating system denies access to `path`. |
| [System.IO.PathTooLongException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.PathTooLongException 'System.IO.PathTooLongException') | if `path` is longer than the system-defined maximum length. |
| [System.IO.DirectoryNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryNotFoundException 'System.IO.DirectoryNotFoundException') | if `path` contains a directory that cannot be found. |
| [System.IO.FileNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileNotFoundException 'System.IO.FileNotFoundException') | if the file at `path` cannot be found. |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | if `path` does not support the read operation. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if `path` cannot be accessed for any reason. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFile-System-String,System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### UploadFile(path,properties) `method`

##### Summary

Uploads a file to SystemLink with metadata.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The absolute path of the file. |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | A set of user-customizable queryable key-value-pairs attached to this file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.UnauthorizedAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UnauthorizedAccessException 'System.UnauthorizedAccessException') | if the operating system denies access to `path`. |
| [System.IO.PathTooLongException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.PathTooLongException 'System.IO.PathTooLongException') | if `path` is longer than the system-defined maximum length. |
| [System.IO.DirectoryNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryNotFoundException 'System.IO.DirectoryNotFoundException') | if `path` contains a directory that cannot be found. |
| [System.IO.FileNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileNotFoundException 'System.IO.FileNotFoundException') | if the file at `path` cannot be found. |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | if `path` does not support the read operation. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if `path` cannot be accessed for any reason. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFile-System-IO-Stream,System-String-'></a>
### UploadFile(stream,name) `method`

##### Summary

Uploads stream data to SystemLink as a file.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | A stream of data to upload. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `stream` or `name` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `stream` does not support the read operation. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if an error occurrs when reading `stream`. |

<a name='M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFile-System-IO-Stream,System-String,System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### UploadFile(stream,name,properties) `method`

##### Summary

Uploads stream data to SystemLink as a file, with metadata.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | A stream of data to upload. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file. |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | A set of user-customizable queryable key-value-pairs attached to this file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `stream` or `name` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `stream` does not support the read operation. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if an error occurrs when reading `stream`. |

<a name='M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFileAsync-System-String-'></a>
### UploadFileAsync(path) `method`

##### Summary

Asynchronously uploads a file to SystemLink.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The absolute path of the file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.UnauthorizedAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UnauthorizedAccessException 'System.UnauthorizedAccessException') | if the operating system denies access to `path`. |
| [System.IO.PathTooLongException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.PathTooLongException 'System.IO.PathTooLongException') | if `path` is longer than the system-defined maximum length. |
| [System.IO.DirectoryNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryNotFoundException 'System.IO.DirectoryNotFoundException') | if `path` contains a directory that cannot be found. |
| [System.IO.FileNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileNotFoundException 'System.IO.FileNotFoundException') | if the file at `path` cannot be found. |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | if `path` does not support the read operation. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if `path` cannot be accessed for any reason. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFileAsync-System-String,System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### UploadFileAsync(path,properties) `method`

##### Summary

Asynchronously uploads a file to SystemLink with metadata.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| path | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The absolute path of the file. |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | A set of user-customizable queryable key-value-pairs attached to this file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `path` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `path` is empty. |
| [System.UnauthorizedAccessException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.UnauthorizedAccessException 'System.UnauthorizedAccessException') | if the operating system denies access to `path`. |
| [System.IO.PathTooLongException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.PathTooLongException 'System.IO.PathTooLongException') | if `path` is longer than the system-defined maximum length. |
| [System.IO.DirectoryNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.DirectoryNotFoundException 'System.IO.DirectoryNotFoundException') | if `path` contains a directory that cannot be found. |
| [System.IO.FileNotFoundException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.FileNotFoundException 'System.IO.FileNotFoundException') | if the file at `path` cannot be found. |
| [System.NotSupportedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.NotSupportedException 'System.NotSupportedException') | if `path` does not support the read operation. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if `path` cannot be accessed for any reason. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFileAsync-System-IO-Stream,System-String-'></a>
### UploadFileAsync(stream,name) `method`

##### Summary

Asynchronously uploads stream data to SystemLink as a file.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | A stream of data to upload. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `stream` or `name` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `stream` does not support the read operation. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if an error occurrs when reading `stream`. |

<a name='M-NationalInstruments-SystemLink-Clients-File-IFileUploader-UploadFileAsync-System-IO-Stream,System-String,System-Collections-Generic-IDictionary{System-String,System-String}-'></a>
### UploadFileAsync(stream,name,properties) `method`

##### Summary

Asynchronously uploads stream data to SystemLink as a file, with metadata.

##### Returns

The ID of the uploaded file.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stream | [System.IO.Stream](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.Stream 'System.IO.Stream') | A stream of data to upload. |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the file. |
| properties | [System.Collections.Generic.IDictionary{System.String,System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IDictionary 'System.Collections.Generic.IDictionary{System.String,System.String}') | A set of user-customizable queryable key-value-pairs attached to this file. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `stream` or `name` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `stream` does not support the read operation. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the File service API call fails. |
| [System.IO.IOException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.IO.IOException 'System.IO.IOException') | if an error occurrs when reading `stream`. |
