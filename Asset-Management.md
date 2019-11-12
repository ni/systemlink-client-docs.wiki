<a name='assembly'></a>
# NationalInstruments.SystemLink.Clients.AssetManagement

## Contents

- [AssetUtilizationStore](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStore')
  - [Dispose()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore-Dispose 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStore.Dispose')
  - [StartUtilization(startUtilizationConfiguration,utilizationCategory,userName,taskName)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-String,System-String,System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStore.StartUtilization(NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration,System.String,System.String,System.String)')
  - [StartUtilization(startUtilizationConfiguration,assetName,utilizationCategory,userName,taskName)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-String,System-String,System-String,System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStore.StartUtilization(NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration,System.String,System.String,System.String,System.String)')
  - [StartUtilization(startUtilizationConfiguration,assetNames,utilizationCategory,userName,taskName)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-Collections-Generic-IEnumerable{System-String},System-String,System-String,System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStore.StartUtilization(NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration,System.Collections.Generic.IEnumerable{System.String},System.String,System.String,System.String)')
- [AssetUtilizationStoreAdapter](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter')
  - [#ctor()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-#ctor 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.#ctor')
  - [AssetUtilizationStoreEndUtilization(utilizationUuid)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-AssetUtilizationStoreEndUtilization-System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.AssetUtilizationStoreEndUtilization(System.String)')
  - [AssetUtilizationStoreStartUtilization(assetNames,utilizationCategory,userName,taskName)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-AssetUtilizationStoreStartUtilization-System-String,System-String,System-String,System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.AssetUtilizationStoreStartUtilization(System.String,System.String,System.String,System.String)')
  - [AssetUtilizationStoreUpdateUtilization(utilizationUuid)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-AssetUtilizationStoreUpdateUtilization-System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.AssetUtilizationStoreUpdateUtilization(System.String)')
  - [CleanStartUtilizationResult(utilizationResult)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-CleanStartUtilizationResult-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.CleanStartUtilizationResult(NationalInstruments.SystemLink.Clients.AssetManagement.InteropStartUtilizationResult)')
  - [Dispose(disposing)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-Dispose-System-Boolean- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.Dispose(System.Boolean)')
  - [Dispose()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-Dispose 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.Dispose')
  - [Finalize()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-Finalize 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.Finalize')
  - [InitializeAssetUtilizationStore()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-InitializeAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.InitializeAssetUtilizationStore')
  - [ShutdownAssetUtilizationStore()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-ShutdownAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter.ShutdownAssetUtilizationStore')
- [AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException')
  - [#ctor(errorCode)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor-System-Int32- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException.#ctor(System.Int32)')
  - [#ctor(message)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor-System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException.#ctor(System.String)')
  - [#ctor(message,innerException)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor-System-String,System-Exception- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException.#ctor(System.String,System.Exception)')
  - [#ctor(serializationInfo,streamingContext)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException.#ctor(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)')
  - [#ctor()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException.#ctor')
  - [ErrorCode](#P-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-ErrorCode 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException.ErrorCode')
  - [GetObjectData()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-GetObjectData-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException.GetObjectData(System.Runtime.Serialization.SerializationInfo,System.Runtime.Serialization.StreamingContext)')
- [AssetUtilizationStoreFactory](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreFactory')
  - [#ctor(assetUtilizationStoreAdapter)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-#ctor-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreFactory.#ctor(NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter)')
  - [#ctor()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-#ctor 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreFactory.#ctor')
  - [CreateAssetUtilizationStore()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-CreateAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreFactory.CreateAssetUtilizationStore')
  - [Dispose()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-Dispose-System-Boolean- 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreFactory.Dispose(System.Boolean)')
  - [Dispose()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-Dispose 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreFactory.Dispose')
- [IAssetUtilizationStore](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStore')
  - [StartUtilization(startUtilizationConfiguration,utilizationCategory,userName,taskName)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-String,System-String,System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStore.StartUtilization(NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration,System.String,System.String,System.String)')
  - [StartUtilization(startUtilizationConfiguration,assetName,utilizationCategory,userName,taskName)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-String,System-String,System-String,System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStore.StartUtilization(NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration,System.String,System.String,System.String,System.String)')
  - [StartUtilization(startUtilizationConfiguration,assetNames,utilizationCategory,userName,taskName)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-Collections-Generic-IEnumerable{System-String},System-String,System-String,System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStore.StartUtilization(NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration,System.Collections.Generic.IEnumerable{System.String},System.String,System.String,System.String)')
- [IAssetUtilizationStoreAdapter](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter')
  - [AssetUtilizationStoreEndUtilization(utilizationUuid)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-AssetUtilizationStoreEndUtilization-System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter.AssetUtilizationStoreEndUtilization(System.String)')
  - [AssetUtilizationStoreStartUtilization(assetNames,utilizationCategory,userName,taskName)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-AssetUtilizationStoreStartUtilization-System-String,System-String,System-String,System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter.AssetUtilizationStoreStartUtilization(System.String,System.String,System.String,System.String)')
  - [AssetUtilizationStoreUpdateUtilization(utilizationUuid)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-AssetUtilizationStoreUpdateUtilization-System-String- 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter.AssetUtilizationStoreUpdateUtilization(System.String)')
  - [CleanStartUtilizationResult(utilizationResult)](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-CleanStartUtilizationResult-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult- 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter.CleanStartUtilizationResult(NationalInstruments.SystemLink.Clients.AssetManagement.InteropStartUtilizationResult)')
  - [InitializeAssetUtilizationStore()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-InitializeAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter.InitializeAssetUtilizationStore')
  - [ShutdownAssetUtilizationStore()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-ShutdownAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter.ShutdownAssetUtilizationStore')
- [IAssetUtilizationStoreFactory](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreFactory 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreFactory')
  - [CreateAssetUtilizationStore()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreFactory-CreateAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreFactory.CreateAssetUtilizationStore')
- [IStartedUtilization](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization 'NationalInstruments.SystemLink.Clients.AssetManagement.IStartedUtilization')
  - [AssetNames](#P-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-AssetNames 'NationalInstruments.SystemLink.Clients.AssetManagement.IStartedUtilization.AssetNames')
  - [TaskName](#P-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-TaskName 'NationalInstruments.SystemLink.Clients.AssetManagement.IStartedUtilization.TaskName')
  - [UserName](#P-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-UserName 'NationalInstruments.SystemLink.Clients.AssetManagement.IStartedUtilization.UserName')
  - [UtilizationCategory](#P-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-UtilizationCategory 'NationalInstruments.SystemLink.Clients.AssetManagement.IStartedUtilization.UtilizationCategory')
  - [Update()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-Update 'NationalInstruments.SystemLink.Clients.AssetManagement.IStartedUtilization.Update')
- [InteropStartUtilizationResult](#T-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult 'NationalInstruments.SystemLink.Clients.AssetManagement.InteropStartUtilizationResult')
  - [ErrorCode](#F-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult-ErrorCode 'NationalInstruments.SystemLink.Clients.AssetManagement.InteropStartUtilizationResult.ErrorCode')
  - [UtilizationUuid](#F-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult-UtilizationUuid 'NationalInstruments.SystemLink.Clients.AssetManagement.InteropStartUtilizationResult.UtilizationUuid')
- [NativeMethods](#T-NationalInstruments-SystemLink-Clients-AssetManagement-NativeMethods 'NationalInstruments.SystemLink.Clients.AssetManagement.NativeMethods')
  - [GetAssetUtilizationClientDllFullPath()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-NativeMethods-GetAssetUtilizationClientDllFullPath 'NationalInstruments.SystemLink.Clients.AssetManagement.NativeMethods.GetAssetUtilizationClientDllFullPath')
- [StartUtilizationConfiguration](#T-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration')
  - [AutogenerateHeartbeats](#P-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration-AutogenerateHeartbeats 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration.AutogenerateHeartbeats')
  - [HeartbeatIntervalInMilliseconds](#P-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration-HeartbeatIntervalInMilliseconds 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration.HeartbeatIntervalInMilliseconds')
  - [CreateDefault()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration-CreateDefault 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration.CreateDefault')
- [StartedUtilization](#T-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization 'NationalInstruments.SystemLink.Clients.AssetManagement.StartedUtilization')
  - [AssetNames](#P-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-AssetNames 'NationalInstruments.SystemLink.Clients.AssetManagement.StartedUtilization.AssetNames')
  - [TaskName](#P-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-TaskName 'NationalInstruments.SystemLink.Clients.AssetManagement.StartedUtilization.TaskName')
  - [UserName](#P-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-UserName 'NationalInstruments.SystemLink.Clients.AssetManagement.StartedUtilization.UserName')
  - [UtilizationCategory](#P-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-UtilizationCategory 'NationalInstruments.SystemLink.Clients.AssetManagement.StartedUtilization.UtilizationCategory')
  - [Dispose()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-Dispose 'NationalInstruments.SystemLink.Clients.AssetManagement.StartedUtilization.Dispose')
  - [Update()](#M-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-Update 'NationalInstruments.SystemLink.Clients.AssetManagement.StartedUtilization.Update')

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore'></a>
## AssetUtilizationStore `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Class containing methods to store asset utilization data locally.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore-Dispose'></a>
### Dispose() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-String,System-String,System-String-'></a>
### StartUtilization(startUtilizationConfiguration,utilizationCategory,userName,taskName) `method`

##### Summary

Starts a utilization task for all assets with the given information about the current running task.

##### Returns

An object containing the utilization that was started.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| startUtilizationConfiguration | [NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration](#T-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration') | Configuration used to start a new utilization. |
| utilizationCategory | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the category of the started utilization. |
| userName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user name of the user that started the utilization session. |
| taskName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the task that is running for the utilization session. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the start utilization operations fails. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | when this object was already disposed. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `utilizationCategory`, `userName`
or `taskName` are null. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-String,System-String,System-String,System-String-'></a>
### StartUtilization(startUtilizationConfiguration,assetName,utilizationCategory,userName,taskName) `method`

##### Summary

Starts a utilization task for the given asset with the given information about the current running task.

##### Returns

An object containing the utilization that was started.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| startUtilizationConfiguration | [NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration](#T-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration') | Configuration used to start a new utilization. |
| assetName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the name of the asset that is being utilized. |
| utilizationCategory | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the category of the started utilization. |
| userName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user name of the user that started the utilization session. |
| taskName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the task that is running for the utilization session. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the start utilization operations fails. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | when this object was already disposed. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `assetName`, `utilizationCategory`,
`userName` or `taskName` are null. |

##### Remarks

The system controller is automatically included in the utilization task.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-Collections-Generic-IEnumerable{System-String},System-String,System-String,System-String-'></a>
### StartUtilization(startUtilizationConfiguration,assetNames,utilizationCategory,userName,taskName) `method`

##### Summary

Starts a utilization task for the specified assets with the given information about the current running task.

##### Returns

An object containing the utilization that was started.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| startUtilizationConfiguration | [NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration](#T-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration') | Configuration used to start a new utilization. |
| assetNames | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | A collection containing the name of the assets that are being utilized. |
| utilizationCategory | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the category of the started utilization. |
| userName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user name of the user that started the utilization session. |
| taskName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the task that is running for the utilization session. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the start utilization operations fails. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | when this object was already disposed. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `assetNames`, `utilizationCategory`,
`userName` or `taskName` are null. |

##### Remarks

The system controller is automatically included in the utilization task.

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter'></a>
## AssetUtilizationStoreAdapter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Concrete implementation of the [IAssetUtilizationStoreAdapter](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter') that calls into the C++ dll of the asset utilization store API.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-#ctor'></a>
### #ctor() `constructor`

##### Summary

Create a new instance of [AssetUtilizationStoreAdapter](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreAdapter').

##### Parameters

This constructor has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-AssetUtilizationStoreEndUtilization-System-String-'></a>
### AssetUtilizationStoreEndUtilization(utilizationUuid) `method`

##### Summary

End the asset utilization.

##### Returns

If the function succeeds, the return value is 0. Otherwise the return value is an error code.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| utilizationUuid | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | UUID of the asset utilization to end. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-AssetUtilizationStoreStartUtilization-System-String,System-String,System-String,System-String-'></a>
### AssetUtilizationStoreStartUtilization(assetNames,utilizationCategory,userName,taskName) `method`

##### Summary

Start a new asset utilization.

##### Returns

Object containing the result of the start utilization operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assetNames | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Names of the assets that are being utilized. |
| utilizationCategory | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the category of the started utilization. |
| userName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user name of the user that started the utilization session. |
| taskName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the task that is running for the utilization session. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-AssetUtilizationStoreUpdateUtilization-System-String-'></a>
### AssetUtilizationStoreUpdateUtilization(utilizationUuid) `method`

##### Summary

Update the asset utilization.

##### Returns

If the function succeeds, the return value is 0. Otherwise the return value is an error code.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| utilizationUuid | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | UUID of the asset utilization to update. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-CleanStartUtilizationResult-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult-'></a>
### CleanStartUtilizationResult(utilizationResult) `method`

##### Summary

Clean the start utilization operation result object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| utilizationResult | [NationalInstruments.SystemLink.Clients.AssetManagement.InteropStartUtilizationResult](#T-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult 'NationalInstruments.SystemLink.Clients.AssetManagement.InteropStartUtilizationResult') | Object to clean. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-Dispose-System-Boolean-'></a>
### Dispose(disposing) `method`

##### Summary

On dispose, clean up any resources used.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| disposing | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Flag for disposing |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-Dispose'></a>
### Dispose() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-Finalize'></a>
### Finalize() `method`

##### Summary

Generic destructor.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-InitializeAssetUtilizationStore'></a>
### InitializeAssetUtilizationStore() `method`

##### Summary

Initialize the asset utilization store.

##### Returns

If the function succeeds, the return value is 0. Otherwise the return value is an error code.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreAdapter-ShutdownAssetUtilizationStore'></a>
### ShutdownAssetUtilizationStore() `method`

##### Summary

Shutdown the asset utilization store.

##### Returns

If the function succeeds, the return value is 0. Otherwise the return value is an error code.

##### Parameters

This method has no parameters.

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException'></a>
## AssetUtilizationStoreException `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Provides the exception that is thrown when an error occurs in asset utilization store.

##### Remarks

Use this class to retrieve information regarding the error that ocurred.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor-System-Int32-'></a>
### #ctor(errorCode) `constructor`

##### Summary

Initializes a new exception with the given error code.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| errorCode | [System.Int32](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Int32 'System.Int32') | Error code. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor-System-String-'></a>
### #ctor(message) `constructor`

##### Summary

Initializes a new exception with the given message.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Exception message. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor-System-String,System-Exception-'></a>
### #ctor(message,innerException) `constructor`

##### Summary

Initializes a new exception with the given message and an inner exception.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| message | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Exception message. |
| innerException | [System.Exception](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Exception 'System.Exception') | Inner exception. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### #ctor(serializationInfo,streamingContext) `constructor`

##### Summary

Initializes a new exception with the given serialization info and streaming context.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| serializationInfo | [System.Runtime.Serialization.SerializationInfo](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Runtime.Serialization.SerializationInfo 'System.Runtime.Serialization.SerializationInfo') | Serialization information. |
| streamingContext | [System.Runtime.Serialization.StreamingContext](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Runtime.Serialization.StreamingContext 'System.Runtime.Serialization.StreamingContext') | Streaming context. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new exception.

##### Parameters

This constructor has no parameters.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-ErrorCode'></a>
### ErrorCode `property`

##### Summary

The AssetUtilization error code corresponding to the exception.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException-GetObjectData-System-Runtime-Serialization-SerializationInfo,System-Runtime-Serialization-StreamingContext-'></a>
### GetObjectData() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory'></a>
## AssetUtilizationStoreFactory `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Class used to create [IAssetUtilizationStore](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStore') instances.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-#ctor-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-'></a>
### #ctor(assetUtilizationStoreAdapter) `constructor`

##### Summary

Create a new asset utilization store factory, given an asset utilization store adapter.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assetUtilizationStoreAdapter | [NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStoreAdapter') | Adapter for the asset utilization store implementation. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-#ctor'></a>
### #ctor() `constructor`

##### Summary

Create a new asset utilization store factory.

##### Parameters

This constructor has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-CreateAssetUtilizationStore'></a>
### CreateAssetUtilizationStore() `method`

##### Summary

Create a new instance of [IAssetUtilizationStore](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStore').

##### Returns

Newly created instance.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the store initialization fails. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-Dispose-System-Boolean-'></a>
### Dispose() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreFactory-Dispose'></a>
### Dispose() `method`

##### Summary

*Inherit from parent.*

##### Parameters

This method has no parameters.

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore'></a>
## IAssetUtilizationStore `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Interface for storing asset utilization data.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-String,System-String,System-String-'></a>
### StartUtilization(startUtilizationConfiguration,utilizationCategory,userName,taskName) `method`

##### Summary

Starts a utilization task for all assets with the given information about the current running task.

##### Returns

An object containing the utilization that was started.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| startUtilizationConfiguration | [NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration](#T-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration') | Configuration used to start a new utilization. |
| utilizationCategory | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the category of the started utilization. |
| userName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user name of the user that started the utilization session. |
| taskName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the task that is running for the utilization session. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the start utilization operations fails. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | when this object was already disposed. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `utilizationCategory`, `userName`
or `taskName` are null. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-String,System-String,System-String,System-String-'></a>
### StartUtilization(startUtilizationConfiguration,assetName,utilizationCategory,userName,taskName) `method`

##### Summary

Starts a utilization task for the given asset with the given information about the current running task.

##### Returns

An object containing the utilization that was started.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| startUtilizationConfiguration | [NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration](#T-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration') | Configuration used to start a new utilization. |
| assetName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the name of the asset that is being utilized. |
| utilizationCategory | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the category of the started utilization. |
| userName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user name of the user that started the utilization session. |
| taskName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the task that is running for the utilization session. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the start utilization operations fails. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | when this object was already disposed. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `assetName`, `utilizationCategory`,
`userName` or `taskName` are null. |

##### Remarks

The system controller is automatically included in the utilization task.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore-StartUtilization-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration,System-Collections-Generic-IEnumerable{System-String},System-String,System-String,System-String-'></a>
### StartUtilization(startUtilizationConfiguration,assetNames,utilizationCategory,userName,taskName) `method`

##### Summary

Starts a utilization task for the specified assets with the given information about the current running task.

##### Returns

An object containing the utilization that was started.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| startUtilizationConfiguration | [NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration](#T-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration 'NationalInstruments.SystemLink.Clients.AssetManagement.StartUtilizationConfiguration') | Configuration used to start a new utilization. |
| assetNames | [System.Collections.Generic.IEnumerable{System.String}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{System.String}') | A collection containing the name of the assets that are being utilized. |
| utilizationCategory | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the category of the started utilization. |
| userName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user name of the user that started the utilization session. |
| taskName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the task that is running for the utilization session. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the start utilization operations fails. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | when this object was already disposed. |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `assetNames`, `utilizationCategory`,
`userName` or `taskName` are null. |

##### Remarks

The system controller is automatically included in the utilization task.

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter'></a>
## IAssetUtilizationStoreAdapter `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Adapter over the asset utilization store dll implementation.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-AssetUtilizationStoreEndUtilization-System-String-'></a>
### AssetUtilizationStoreEndUtilization(utilizationUuid) `method`

##### Summary

End the asset utilization.

##### Returns

If the function succeeds, the return value is 0. Otherwise the return value is an error code.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| utilizationUuid | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | UUID of the asset utilization to end. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-AssetUtilizationStoreStartUtilization-System-String,System-String,System-String,System-String-'></a>
### AssetUtilizationStoreStartUtilization(assetNames,utilizationCategory,userName,taskName) `method`

##### Summary

Start a new asset utilization.

##### Returns

Object containing the result of the start utilization operation.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| assetNames | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | Names of the assets that are being utilized. |
| utilizationCategory | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | A string containing the category of the started utilization. |
| userName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user name of the user that started the utilization session. |
| taskName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of the task that is running for the utilization session. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-AssetUtilizationStoreUpdateUtilization-System-String-'></a>
### AssetUtilizationStoreUpdateUtilization(utilizationUuid) `method`

##### Summary

Update the asset utilization.

##### Returns

If the function succeeds, the return value is 0. Otherwise the return value is an error code.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| utilizationUuid | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | UUID of the asset utilization to update. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-CleanStartUtilizationResult-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult-'></a>
### CleanStartUtilizationResult(utilizationResult) `method`

##### Summary

Clean the start utilization operation result object.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| utilizationResult | [NationalInstruments.SystemLink.Clients.AssetManagement.InteropStartUtilizationResult](#T-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult 'NationalInstruments.SystemLink.Clients.AssetManagement.InteropStartUtilizationResult') | Object to clean. |

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-InitializeAssetUtilizationStore'></a>
### InitializeAssetUtilizationStore() `method`

##### Summary

Initialize the asset utilization store.

##### Returns

If the function succeeds, the return value is 0. Otherwise the return value is an error code.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreAdapter-ShutdownAssetUtilizationStore'></a>
### ShutdownAssetUtilizationStore() `method`

##### Summary

Shutdown the asset utilization store.

##### Returns

If the function succeeds, the return value is 0. Otherwise the return value is an error code.

##### Parameters

This method has no parameters.

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreFactory'></a>
## IAssetUtilizationStoreFactory `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Interface used to create [IAssetUtilizationStore](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStore') instances.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStoreFactory-CreateAssetUtilizationStore'></a>
### CreateAssetUtilizationStore() `method`

##### Summary

Create a new instance of [IAssetUtilizationStore](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStore').

##### Returns

Newly created instance.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the store initialization fails. |

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization'></a>
## IStartedUtilization `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Interface for handling ongoing asset utilization.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-AssetNames'></a>
### AssetNames `property`

##### Summary

Gets the names of the utilized assets.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-TaskName'></a>
### TaskName `property`

##### Summary

Gets the name of the task for the utilization.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-UserName'></a>
### UserName `property`

##### Summary

Gets the name of the user that started the utilization.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-UtilizationCategory'></a>
### UtilizationCategory `property`

##### Summary

Gets the category of the utilization.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization-Update'></a>
### Update() `method`

##### Summary

Updates the utilization task with a heartbeat which means that the utilization task is still in progress.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the update utilization operation fails. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | when this object was already disposed. |

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult'></a>
## InteropStartUtilizationResult `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Class containing the result of the store start utilization operation.

<a name='F-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult-ErrorCode'></a>
### ErrorCode `constants`

##### Summary

Error code returned by the Start Utilization operation.

<a name='F-NationalInstruments-SystemLink-Clients-AssetManagement-InteropStartUtilizationResult-UtilizationUuid'></a>
### UtilizationUuid `constants`

##### Summary

Integer handle for Utilization Unique Identifier.

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-NativeMethods'></a>
## NativeMethods `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Wrapper over the asset utilization store dll written in C++.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-NativeMethods-GetAssetUtilizationClientDllFullPath'></a>
### GetAssetUtilizationClientDllFullPath() `method`

##### Summary

Obtain the full path of the Asset Management utilization store library based on the process bitness and Skyline install directory.

##### Returns



##### Parameters

This method has no parameters.

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration'></a>
## StartUtilizationConfiguration `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Configuration object used by [IAssetUtilizationStore](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IAssetUtilizationStore 'NationalInstruments.SystemLink.Clients.AssetManagement.IAssetUtilizationStore') to create and start an utilization.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration-AutogenerateHeartbeats'></a>
### AutogenerateHeartbeats `property`

##### Summary

Flag for specifying whether to autogenerate heart beats

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration-HeartbeatIntervalInMilliseconds'></a>
### HeartbeatIntervalInMilliseconds `property`

##### Summary

Heartbeat interval, in milliseconds.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-StartUtilizationConfiguration-CreateDefault'></a>
### CreateDefault() `method`

##### Summary

Default configuration for a [IStartedUtilization](#T-NationalInstruments-SystemLink-Clients-AssetManagement-IStartedUtilization 'NationalInstruments.SystemLink.Clients.AssetManagement.IStartedUtilization') that has autogenerated
heartbeats every 5 minutes.

##### Parameters

This method has no parameters.

<a name='T-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization'></a>
## StartedUtilization `type`

##### Namespace

NationalInstruments.SystemLink.Clients.AssetManagement

##### Summary

Class containing an ongoing asset utilization.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-AssetNames'></a>
### AssetNames `property`

##### Summary

Gets the names of the utilized assets.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-TaskName'></a>
### TaskName `property`

##### Summary

Gets the task for the utilization.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-UserName'></a>
### UserName `property`

##### Summary

Gets the user that started the utilization.

<a name='P-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-UtilizationCategory'></a>
### UtilizationCategory `property`

##### Summary

Gets the category of the utilization.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-Dispose'></a>
### Dispose() `method`

##### Summary

Ends the utilization task.

##### Parameters

This method has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-AssetManagement-StartedUtilization-Update'></a>
### Update() `method`

##### Summary

Updates the utilization task with a heartbeat which means that the utilization task is still in progress.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException](#T-NationalInstruments-SystemLink-Clients-AssetManagement-AssetUtilizationStoreException 'NationalInstruments.SystemLink.Clients.AssetManagement.AssetUtilizationStoreException') | when the update utilization operation fails. |
| [System.ObjectDisposedException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ObjectDisposedException 'System.ObjectDisposedException') | when this object was already disposed. |
