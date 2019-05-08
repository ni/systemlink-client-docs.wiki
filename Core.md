<a name='assembly'></a>
# NationalInstruments.SystemLink.Clients.Core

## Contents

- [ApiError](#T-NationalInstruments-SystemLink-Clients-Core-ApiError 'NationalInstruments.SystemLink.Clients.Core.ApiError')
  - [Args](#P-NationalInstruments-SystemLink-Clients-Core-ApiError-Args 'NationalInstruments.SystemLink.Clients.Core.ApiError.Args')
  - [Code](#P-NationalInstruments-SystemLink-Clients-Core-ApiError-Code 'NationalInstruments.SystemLink.Clients.Core.ApiError.Code')
  - [InnerErrors](#P-NationalInstruments-SystemLink-Clients-Core-ApiError-InnerErrors 'NationalInstruments.SystemLink.Clients.Core.ApiError.InnerErrors')
  - [Message](#P-NationalInstruments-SystemLink-Clients-Core-ApiError-Message 'NationalInstruments.SystemLink.Clients.Core.ApiError.Message')
  - [Name](#P-NationalInstruments-SystemLink-Clients-Core-ApiError-Name 'NationalInstruments.SystemLink.Clients.Core.ApiError.Name')
  - [ResourceId](#P-NationalInstruments-SystemLink-Clients-Core-ApiError-ResourceId 'NationalInstruments.SystemLink.Clients.Core.ApiError.ResourceId')
  - [ResourceType](#P-NationalInstruments-SystemLink-Clients-Core-ApiError-ResourceType 'NationalInstruments.SystemLink.Clients.Core.ApiError.ResourceType')
- [ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException')
  - [#ctor()](#M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor 'NationalInstruments.SystemLink.Clients.Core.ApiException.#ctor')
  - [#ctor(message)](#M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-System-String- 'NationalInstruments.SystemLink.Clients.Core.ApiException.#ctor(System.String)')
  - [#ctor(error)](#M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-NationalInstruments-SystemLink-Clients-Core-ApiError- 'NationalInstruments.SystemLink.Clients.Core.ApiException.#ctor(NationalInstruments.SystemLink.Clients.Core.ApiError)')
  - [#ctor(message,inner)](#M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-System-String,System-Exception- 'NationalInstruments.SystemLink.Clients.Core.ApiException.#ctor(System.String,System.Exception)')
  - [#ctor(error,inner)](#M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-NationalInstruments-SystemLink-Clients-Core-ApiError,System-Exception- 'NationalInstruments.SystemLink.Clients.Core.ApiException.#ctor(NationalInstruments.SystemLink.Clients.Core.ApiError,System.Exception)')
  - [#ctor()](#M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'NationalInstruments.SystemLink.Clients.Core.ApiException.#ctor(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)')
  - [Error](#P-NationalInstruments-SystemLink-Clients-Core-ApiException-Error 'NationalInstruments.SystemLink.Clients.Core.ApiException.Error')
  - [GetObjectData()](#M-NationalInstruments-SystemLink-Clients-Core-ApiException-GetObjectData-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'NationalInstruments.SystemLink.Clients.Core.ApiException.GetObjectData(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)')
- [CloudHttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-CloudHttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.CloudHttpConfiguration')
  - [#ctor(apiKey)](#M-NationalInstruments-SystemLink-Clients-Core-CloudHttpConfiguration-#ctor-System-String- 'NationalInstruments.SystemLink.Clients.Core.CloudHttpConfiguration.#ctor(System.String)')
- [HttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration')
  - [#ctor(serverUri)](#M-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-#ctor-System-Uri- 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.#ctor(System.Uri)')
  - [#ctor(serverUri,username,password)](#M-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-#ctor-System-Uri,System-String,System-String- 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.#ctor(System.Uri,System.String,System.String)')
  - [#ctor(serverUri,apiKey)](#M-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-#ctor-System-Uri,System-String- 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.#ctor(System.Uri,System.String)')
  - [DefaultTimeoutMilliseconds](#F-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-DefaultTimeoutMilliseconds 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.DefaultTimeoutMilliseconds')
  - [ApiKeys](#P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-ApiKeys 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.ApiKeys')
  - [Password](#P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-Password 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.Password')
  - [ServerUri](#P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-ServerUri 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.ServerUri')
  - [TimeoutMilliseconds](#P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-TimeoutMilliseconds 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.TimeoutMilliseconds')
  - [UserAgent](#P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-UserAgent 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.UserAgent')
  - [Username](#P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-Username 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.Username')
- [HttpConfigurationManager](#T-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager 'NationalInstruments.SystemLink.Clients.Core.HttpConfigurationManager')
  - [HttpLocalhostConfigurationId](#F-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager-HttpLocalhostConfigurationId 'NationalInstruments.SystemLink.Clients.Core.HttpConfigurationManager.HttpLocalhostConfigurationId')
  - [HttpMasterConfigurationId](#F-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager-HttpMasterConfigurationId 'NationalInstruments.SystemLink.Clients.Core.HttpConfigurationManager.HttpMasterConfigurationId')
  - [GetConfiguration()](#M-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager-GetConfiguration 'NationalInstruments.SystemLink.Clients.Core.HttpConfigurationManager.GetConfiguration')
  - [GetConfiguration(id,enableFallbacks)](#M-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager-GetConfiguration-System-String,System-Boolean- 'NationalInstruments.SystemLink.Clients.Core.HttpConfigurationManager.GetConfiguration(System.String,System.Boolean)')
- [IHttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration')
  - [ApiKeys](#P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-ApiKeys 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration.ApiKeys')
  - [Password](#P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-Password 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration.Password')
  - [ServerUri](#P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-ServerUri 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration.ServerUri')
  - [TimeoutMilliseconds](#P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-TimeoutMilliseconds 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration.TimeoutMilliseconds')
  - [UserAgent](#P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-UserAgent 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration.UserAgent')
  - [Username](#P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-Username 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration.Username')

<a name='T-NationalInstruments-SystemLink-Clients-Core-ApiError'></a>
## ApiError `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Core

##### Summary

Represents the standard error structure for SystemLink API responses.

<a name='P-NationalInstruments-SystemLink-Clients-Core-ApiError-Args'></a>
### Args `property`

##### Summary

Gets or sets the list of positional arguments formatted into the error.

<a name='P-NationalInstruments-SystemLink-Clients-Core-ApiError-Code'></a>
### Code `property`

##### Summary

Gets or sets the numeric code associated with the error.

<a name='P-NationalInstruments-SystemLink-Clients-Core-ApiError-InnerErrors'></a>
### InnerErrors `property`

##### Summary

Gets or sets the list of inner errors.

<a name='P-NationalInstruments-SystemLink-Clients-Core-ApiError-Message'></a>
### Message `property`

##### Summary

Gets or sets the error message.

<a name='P-NationalInstruments-SystemLink-Clients-Core-ApiError-Name'></a>
### Name `property`

##### Summary

Gets or sets the name of the error.

<a name='P-NationalInstruments-SystemLink-Clients-Core-ApiError-ResourceId'></a>
### ResourceId `property`

##### Summary

Gets or sets the ID of the resource associated with the error, if any.
Set [ResourceType](#P-NationalInstruments-SystemLink-Clients-Core-ApiError-ResourceType 'NationalInstruments.SystemLink.Clients.Core.ApiError.ResourceType') when setting this property.

<a name='P-NationalInstruments-SystemLink-Clients-Core-ApiError-ResourceType'></a>
### ResourceType `property`

##### Summary

Gets or sets the type of resource associated with the error, if any.
Set this when setting [ResourceId](#P-NationalInstruments-SystemLink-Clients-Core-ApiError-ResourceId 'NationalInstruments.SystemLink.Clients.Core.ApiError.ResourceId').

<a name='T-NationalInstruments-SystemLink-Clients-Core-ApiException'></a>
## ApiException `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Core

##### Summary

Represents errors that occur when calling SystemLink APIs.

<a name='M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes an empty exception.

##### Parameters

This constructor has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-System-String-'></a>
### #ctor(message) `constructor`

##### Summary

Initializes an exception with a message.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message describing the error. |

<a name='M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-NationalInstruments-SystemLink-Clients-Core-ApiError-'></a>
### #ctor(error) `constructor`

##### Summary

Initializes an exception from an [ApiError](#T-NationalInstruments-SystemLink-Clients-Core-ApiError 'NationalInstruments.SystemLink.Clients.Core.ApiError').

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| error | [NationalInstruments.SystemLink.Clients.Core.ApiError](#T-NationalInstruments-SystemLink-Clients-Core-ApiError 'NationalInstruments.SystemLink.Clients.Core.ApiError') | The error returned by the API. |

<a name='M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-System-String,System-Exception-'></a>
### #ctor(message,inner) `constructor`

##### Summary

Initializes an exception with a message and inner exception.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The message describing the error. |
| inner | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | The inner exception that caused the error. |

<a name='M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-NationalInstruments-SystemLink-Clients-Core-ApiError,System-Exception-'></a>
### #ctor(error,inner) `constructor`

##### Summary

Initializes an exception from an [ApiError](#T-NationalInstruments-SystemLink-Clients-Core-ApiError 'NationalInstruments.SystemLink.Clients.Core.ApiError') with an inner exception.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| error | [NationalInstruments.SystemLink.Clients.Core.ApiError](#T-NationalInstruments-SystemLink-Clients-Core-ApiError 'NationalInstruments.SystemLink.Clients.Core.ApiError') | The error returned by the API. |
| inner | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | The inner exception that caused the error. |

<a name='M-NationalInstruments-SystemLink-Clients-Core-ApiException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor() `constructor`

##### Summary

Deserializes an exception.

##### Parameters

This constructor has no parameters.

<a name='P-NationalInstruments-SystemLink-Clients-Core-ApiException-Error'></a>
### Error `property`

##### Summary

Gets the error information returned by the SystemLink API, or null if
the API did not return one or the error occurred trying to call the API.

<a name='M-NationalInstruments-SystemLink-Clients-Core-ApiException-GetObjectData-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### GetObjectData() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='T-NationalInstruments-SystemLink-Clients-Core-CloudHttpConfiguration'></a>
## CloudHttpConfiguration `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Core

##### Summary

An [HttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration') specifically for use with SystemLink Cloud.

<a name='M-NationalInstruments-SystemLink-Clients-Core-CloudHttpConfiguration-#ctor-System-String-'></a>
### #ctor(apiKey) `constructor`

##### Summary

Initializes a configuration for SystemLink Cloud using API
key-based authentication.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| apiKey | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The API key to send with requests. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `apiKey` is null. |

<a name='T-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration'></a>
## HttpConfiguration `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Core

##### Summary

Contains common configuration information for using HTTP client APIs for SystemLink.

<a name='M-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-#ctor-System-Uri-'></a>
### #ctor(serverUri) `constructor`

##### Summary

Initializes a configuration with anonymous access. Any API calls
that require authorization will fail.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serverUri | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') | The scheme, host, and port (if not default)
of the web server hosting the SystemLink service to connect to.
Additional Uri properties such as [PathAndQuery](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.PathAndQuery 'System.Uri.PathAndQuery') are ignored. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `serverUri` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `serverUri` is missing scheme or host information. |

<a name='M-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-#ctor-System-Uri,System-String,System-String-'></a>
### #ctor(serverUri,username,password) `constructor`

##### Summary

Initializes a configuration with username and password-based HTTP
authentication. Only valid for SystemLink server. HTTPS is highly recommended:
sending a password over HTTP can be intercepted by other devices with access
to the network.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serverUri | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') | The scheme, host, and port (if not default)
of the web server hosting the SystemLink service to connect to.
Additional Uri properties such as [PathAndQuery](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.PathAndQuery 'System.Uri.PathAndQuery') are ignored. |
| username | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the user to use when authorization is required. |
| password | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user's password to use when authorization is required. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `serverUri`,
`username`, or `password` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `serverUri` is missing scheme or host information. |

<a name='M-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-#ctor-System-Uri,System-String-'></a>
### #ctor(serverUri,apiKey) `constructor`

##### Summary

Initializes a configuration with API key-based authentication. Only
valid for SystemLink cloud. HTTPS is highly recommended: sending an
API key over HTTP can be intercepted by other devices with access
to the network.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serverUri | [System.Uri](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri 'System.Uri') | The scheme, host, and port (if not default)
of the web server hosting the SystemLink service to connect to.
Additional Uri properties such as [PathAndQuery](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.PathAndQuery 'System.Uri.PathAndQuery') are ignored. |
| apiKey | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The API key to send with requests. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `serverUri` or `apiKey` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `serverUri` is missing scheme or host information. |

<a name='F-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-DefaultTimeoutMilliseconds'></a>
### DefaultTimeoutMilliseconds `constants`

##### Summary

The default value of [TimeoutMilliseconds](#P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-TimeoutMilliseconds 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration.TimeoutMilliseconds') to use when
making API calls.

<a name='P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-ApiKeys'></a>
### ApiKeys `property`

##### Summary

Gets the available API keys to use for authorization, or null if none were provided.

<a name='P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-Password'></a>
### Password `property`

##### Summary

Gets the password to use for HTTP authentication, or null if none was provided.

<a name='P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-ServerUri'></a>
### ServerUri `property`

##### Summary

Gets the [Scheme](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.Scheme 'System.Uri.Scheme'), [Host](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.Host 'System.Uri.Host'), and [Port](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.Port 'System.Uri.Port')
of the web server hosting the SystemLink service to connect to. Additional Uri
properties such as [PathAndQuery](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.PathAndQuery 'System.Uri.PathAndQuery') are ignored.

<a name='P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-TimeoutMilliseconds'></a>
### TimeoutMilliseconds `property`

##### Summary

Gets or sets the number of milliseconds before a request times out with an error.
Changing the timeout will not affect APIs that have already read the configuration.

<a name='P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-UserAgent'></a>
### UserAgent `property`

##### Summary

Gets or sets the string to pass the web server as the product name or names making the request,
or null to use a library-specific default.
Changing the user-agent will not affect APIs that have already read the configuration.

<a name='P-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration-Username'></a>
### Username `property`

##### Summary

Gets the username to use for HTTP authentication, or null if none was provided.

<a name='T-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager'></a>
## HttpConfigurationManager `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Core

##### Summary

Factory for [HttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-HttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.HttpConfiguration') objects.

<a name='F-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager-HttpLocalhostConfigurationId'></a>
### HttpLocalhostConfigurationId `constants`

##### Summary

The default ID of the SystemLink Server's configuration on the SystemLink Server itself.

<a name='F-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager-HttpMasterConfigurationId'></a>
### HttpMasterConfigurationId `constants`

##### Summary

The default ID of the SystemLink Server's configuration on systems registered using SystemLink Client.

<a name='M-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager-GetConfiguration'></a>
### GetConfiguration() `method`

##### Summary

Gets the default configuration.

##### Returns

The default configuration.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the default configuration is not found. |

<a name='M-NationalInstruments-SystemLink-Clients-Core-HttpConfigurationManager-GetConfiguration-System-String,System-Boolean-'></a>
### GetConfiguration(id,enableFallbacks) `method`

##### Summary

Gets a configuration by ID.

##### Returns

The configuration.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The ID of the configuration to find. |
| enableFallbacks | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether or not to fallback to other known configurations, if `id` is unavailable. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `id` is null and `enableFallbacks` is false. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if no configuration with the provided ID is found, and no fallbacks were viable. |

<a name='T-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration'></a>
## IHttpConfiguration `type`

##### Namespace

NationalInstruments.SystemLink.Clients.Core

##### Summary

Represents the configuration for accessing a SystemLink service over HTTP.

<a name='P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-ApiKeys'></a>
### ApiKeys `property`

##### Summary

Gets the available API keys to use for authorization, or null if none were provided.

<a name='P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-Password'></a>
### Password `property`

##### Summary

Gets the password to use for HTTP authentication, or null if none was provided.

<a name='P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-ServerUri'></a>
### ServerUri `property`

##### Summary

Gets the [Scheme](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.Scheme 'System.Uri.Scheme'), [Host](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.Host 'System.Uri.Host'), and [Port](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.Port 'System.Uri.Port')
of the web server hosting the SystemLink service to connect to. Additional Uri
properties such as [PathAndQuery](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Uri.PathAndQuery 'System.Uri.PathAndQuery') are ignored.

<a name='P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-TimeoutMilliseconds'></a>
### TimeoutMilliseconds `property`

##### Summary

Gets the number of milliseconds before a request times out with an error.

<a name='P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-UserAgent'></a>
### UserAgent `property`

##### Summary

Gets the string to pass the web server as the product name or names making the request,
or null to use a library-specific default.

<a name='P-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-Username'></a>
### Username `property`

##### Summary

Gets the username to use for HTTP authentication, or null if none was provided.
