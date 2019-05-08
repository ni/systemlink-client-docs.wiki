<a name='assembly'></a>
# NationalInstruments.SystemLink.Clients.TestMonitor

## Contents

- [ITestDataManager](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager')
  - [CreateResult(resultData)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateResult-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.CreateResult(NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [CreateResultAsync(resultData)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateResultAsync-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.CreateResultAsync(NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [CreateStep(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateStep-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.CreateStep(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
  - [CreateStepAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateStepAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.CreateStepAsync(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
  - [CreateSteps(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateSteps-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.CreateSteps(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData})')
  - [CreateStepsAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateStepsAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.CreateStepsAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData})')
  - [UpdateResult(resultId,resultData)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-UpdateResult-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.UpdateResult(System.Guid,NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [UpdateResult(resultId,resultData,replace)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-UpdateResult-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.UpdateResult(System.Guid,NationalInstruments.SystemLink.Clients.TestMonitor.ResultData,System.Boolean)')
  - [UpdateResultAsync(resultId,resultData)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-UpdateResultAsync-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.UpdateResultAsync(System.Guid,NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [UpdateResultAsync(resultId,resultData,replace)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-UpdateResultAsync-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestDataManager.UpdateResultAsync(System.Guid,NationalInstruments.SystemLink.Clients.TestMonitor.ResultData,System.Boolean)')
- [ITestResult](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult')
  - [AutoUpdateTotalTime](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-AutoUpdateTotalTime 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.AutoUpdateTotalTime')
  - [Data](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Data 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.Data')
  - [Id](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Id 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.Id')
  - [UpdatedAt](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-UpdatedAt 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.UpdatedAt')
  - [CreateStep(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-CreateStep-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.CreateStep(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
  - [CreateStepAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-CreateStepAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.CreateStepAsync(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
  - [CreateSteps(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-CreateSteps-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.CreateSteps(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData})')
  - [CreateStepsAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-CreateStepsAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.CreateStepsAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData})')
  - [DetermineStatusFromSteps()](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-DetermineStatusFromSteps 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.DetermineStatusFromSteps')
  - [DetermineStatusFromStepsAsync()](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-DetermineStatusFromStepsAsync 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.DetermineStatusFromStepsAsync')
  - [Update(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Update-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.Update(NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [Update(data,replace)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Update-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.Update(NationalInstruments.SystemLink.Clients.TestMonitor.ResultData,System.Boolean)')
  - [UpdateAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-UpdateAsync-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.UpdateAsync(NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [UpdateAsync(data,replace)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-UpdateAsync-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.UpdateAsync(NationalInstruments.SystemLink.Clients.TestMonitor.ResultData,System.Boolean)')
- [ITestStep](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep')
  - [Data](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-Data 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.Data')
  - [ParentId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-ParentId 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.ParentId')
  - [ResultId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-ResultId 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.ResultId')
  - [UpdatedAt](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-UpdatedAt 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.UpdatedAt')
  - [CreateStep(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-CreateStep-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.CreateStep(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
  - [CreateStepAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-CreateStepAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.CreateStepAsync(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
  - [CreateSteps(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-CreateSteps-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.CreateSteps(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData})')
  - [CreateStepsAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-CreateStepsAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.CreateStepsAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData})')
  - [Update(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-Update-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.Update(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
  - [UpdateAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-UpdateAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestStep.UpdateAsync(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
- [NamedValue](#T-NationalInstruments-SystemLink-Clients-TestMonitor-NamedValue 'NationalInstruments.SystemLink.Clients.TestMonitor.NamedValue')
  - [#ctor(name,value)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-NamedValue-#ctor-System-String,System-Object- 'NationalInstruments.SystemLink.Clients.TestMonitor.NamedValue.#ctor(System.String,System.Object)')
  - [Name](#P-NationalInstruments-SystemLink-Clients-TestMonitor-NamedValue-Name 'NationalInstruments.SystemLink.Clients.TestMonitor.NamedValue.Name')
  - [Value](#P-NationalInstruments-SystemLink-Clients-TestMonitor-NamedValue-Value 'NationalInstruments.SystemLink.Clients.TestMonitor.NamedValue.Value')
- [ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData')
  - [FileIds](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-FileIds 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.FileIds')
  - [HostName](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-HostName 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.HostName')
  - [Keywords](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Keywords 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.Keywords')
  - [Operator](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Operator 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.Operator')
  - [Product](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Product 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.Product')
  - [ProgramName](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-ProgramName 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.ProgramName')
  - [Properties](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Properties 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.Properties')
  - [SerialNumber](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-SerialNumber 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.SerialNumber')
  - [StartedAt](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-StartedAt 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.StartedAt')
  - [Status](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Status 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.Status')
  - [SystemId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-SystemId 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.SystemId')
  - [TotalTimeInSeconds](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-TotalTimeInSeconds 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.TotalTimeInSeconds')
- [Status](#T-NationalInstruments-SystemLink-Clients-TestMonitor-Status 'NationalInstruments.SystemLink.Clients.TestMonitor.Status')
  - [#ctor(statusType)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-Status-#ctor-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType- 'NationalInstruments.SystemLink.Clients.TestMonitor.Status.#ctor(NationalInstruments.SystemLink.Clients.TestMonitor.StatusType)')
  - [#ctor(statusType,statusName)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-Status-#ctor-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType,System-String- 'NationalInstruments.SystemLink.Clients.TestMonitor.Status.#ctor(NationalInstruments.SystemLink.Clients.TestMonitor.StatusType,System.String)')
  - [#ctor(statusName)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-Status-#ctor-System-String- 'NationalInstruments.SystemLink.Clients.TestMonitor.Status.#ctor(System.String)')
  - [StatusName](#P-NationalInstruments-SystemLink-Clients-TestMonitor-Status-StatusName 'NationalInstruments.SystemLink.Clients.TestMonitor.Status.StatusName')
  - [StatusType](#P-NationalInstruments-SystemLink-Clients-TestMonitor-Status-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.Status.StatusType')
- [StatusType](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType')
  - [Custom](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Custom 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Custom')
  - [Done](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Done 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Done')
  - [Errored](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Errored 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Errored')
  - [Failed](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Failed 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Failed')
  - [Looping](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Looping 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Looping')
  - [Passed](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Passed 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Passed')
  - [Running](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Running 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Running')
  - [Skipped](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Skipped 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Skipped')
  - [Terminated](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Terminated 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Terminated')
  - [TimedOut](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-TimedOut 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.TimedOut')
  - [Waiting](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Waiting 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Waiting')
- [StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData')
  - [#ctor()](#M-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-#ctor 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.#ctor')
  - [#ctor(stepId,resultId,parentId)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-#ctor-System-String,System-Guid,System-String- 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.#ctor(System.String,System.Guid,System.String)')
  - [DataModel](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-DataModel 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.DataModel')
  - [Inputs](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Inputs 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.Inputs')
  - [Name](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Name 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.Name')
  - [Outputs](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Outputs 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.Outputs')
  - [Parameters](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Parameters 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.Parameters')
  - [ParentId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-ParentId 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.ParentId')
  - [ResultId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-ResultId 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.ResultId')
  - [StartedAt](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StartedAt 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.StartedAt')
  - [Status](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Status 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.Status')
  - [StepId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StepId 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.StepId')
  - [StepType](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StepType 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.StepType')
  - [Text](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Text 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.Text')
  - [TotalTimeInSeconds](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-TotalTimeInSeconds 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.TotalTimeInSeconds')
- [TestDataManager](#T-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager')
  - [#ctor()](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-#ctor 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.#ctor')
  - [#ctor(configuration)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-#ctor-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.#ctor(NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration)')
  - [AutoUpdateTotalTime](#P-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-AutoUpdateTotalTime 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.AutoUpdateTotalTime')
  - [CreateResult(resultData)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateResult-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.CreateResult(NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [CreateResultAsync(resultData)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateResultAsync-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.CreateResultAsync(NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [CreateStep(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateStep-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.CreateStep(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
  - [CreateStepAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateStepAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.CreateStepAsync(NationalInstruments.SystemLink.Clients.TestMonitor.StepData)')
  - [CreateSteps(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateSteps-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.CreateSteps(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData})')
  - [CreateStepsAsync(data)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateStepsAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.CreateStepsAsync(System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData})')
  - [UpdateResult(resultId,resultData)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-UpdateResult-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.UpdateResult(System.Guid,NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [UpdateResult(resultId,resultData,replace)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-UpdateResult-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.UpdateResult(System.Guid,NationalInstruments.SystemLink.Clients.TestMonitor.ResultData,System.Boolean)')
  - [UpdateResultAsync(resultId,resultData)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-UpdateResultAsync-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.UpdateResultAsync(System.Guid,NationalInstruments.SystemLink.Clients.TestMonitor.ResultData)')
  - [UpdateResultAsync(resultId,resultData,replace)](#M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-UpdateResultAsync-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean- 'NationalInstruments.SystemLink.Clients.TestMonitor.TestDataManager.UpdateResultAsync(System.Guid,NationalInstruments.SystemLink.Clients.TestMonitor.ResultData,System.Boolean)')

<a name='T-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager'></a>
## ITestDataManager `type`

##### Namespace

NationalInstruments.SystemLink.Clients.TestMonitor

##### Summary

Represents common operations on test data.

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateResult-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### CreateResult(resultData) `method`

##### Summary

Creates a test result from its associated data.

##### Returns

The created test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | Data elements describing the result to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateResultAsync-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### CreateResultAsync(resultData) `method`

##### Summary

Asynchronously creates a test result from its associated data.

##### Returns

The created test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | Data elements describing the result to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateStep-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### CreateStep(data) `method`

##### Summary

Creates a new step by ID.

##### Returns

The created test step.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | Data elements describing the step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` does not have a Result ID. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateStepAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### CreateStepAsync(data) `method`

##### Summary

Asynchronously creates a new step by ID.

##### Returns

The created test step.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | Data elements describing the step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` does not have a Result ID. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateSteps-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}-'></a>
### CreateSteps(data) `method`

##### Summary

Creates multiple new steps by ID.

##### Returns

The created test steps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}') | Multiple sets of data elements, each describing a single step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` contains a null element, or contains an element without a result ID. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-CreateStepsAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}-'></a>
### CreateStepsAsync(data) `method`

##### Summary

Asynchronously creates multiple new steps by ID.

##### Returns

The created test steps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}') | Multiple sets of data elements, each describing a single step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` contains a null element, or contains an element without a result ID. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-UpdateResult-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### UpdateResult(resultId,resultData) `method`

##### Summary

Updates a test result by ID with new data.

##### Returns

The updated test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The ID of the result to update. |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update `resultId` with. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-UpdateResult-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean-'></a>
### UpdateResult(resultId,resultData,replace) `method`

##### Summary

Updates a test result by ID with new data, and optionally replaces keywords and properties.

##### Returns

The updated test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The ID of the result to update. |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update `resultData` with. |
| replace | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to fully replace `resultId`'s keywords and properties with the given data instead of merging them. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-UpdateResultAsync-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### UpdateResultAsync(resultId,resultData) `method`

##### Summary

Asynchronously updates a test result by ID with new data.

##### Returns

The updated test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The ID of the result to update. |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update `resultId` with. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestDataManager-UpdateResultAsync-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean-'></a>
### UpdateResultAsync(resultId,resultData,replace) `method`

##### Summary

Asynchronously updates a test result by ID with new data, and optionally replaces keywords and properties.

##### Returns

The updated test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The ID of the result to update. |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update `resultData` with. |
| replace | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to fully replace `resultId`'s keywords and properties with the given data instead of merging them. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult'></a>
## ITestResult `type`

##### Namespace

NationalInstruments.SystemLink.Clients.TestMonitor

##### Summary

Represents a single test result, which corresponds to a single test run or sequence.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-AutoUpdateTotalTime'></a>
### AutoUpdateTotalTime `property`

##### Summary

Indicates whether or not to auto-calculate this result's [TotalTimeInSeconds](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-TotalTimeInSeconds 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.TotalTimeInSeconds') property when creating or updating steps.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Data'></a>
### Data `property`

##### Summary

Gets the user-defined data fields associated with this result.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Id'></a>
### Id `property`

##### Summary

Gets a unique identifier for this result.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-UpdatedAt'></a>
### UpdatedAt `property`

##### Summary

Gets the time at which this result was most recently updated.

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-CreateStep-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### CreateStep(data) `method`

##### Summary

Creates a new step as a child of this result.

##### Returns

The created test step.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | Data elements describing the step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-CreateStepAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### CreateStepAsync(data) `method`

##### Summary

Asynchronously creates a new step as a child of this result.

##### Returns

The created test step.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | Data elements describing the step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-CreateSteps-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}-'></a>
### CreateSteps(data) `method`

##### Summary

Creates multiple new steps as a child of this result.

##### Returns

The created test steps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}') | Multiple sets of data elements, each describing a single step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` contains a null element. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-CreateStepsAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}-'></a>
### CreateStepsAsync(data) `method`

##### Summary

Asynchronously creates multiple new steps as a child of this result.

##### Returns

The created test steps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}') | Multiple sets of data elements, each describing a single step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` contains a null element. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-DetermineStatusFromSteps'></a>
### DetermineStatusFromSteps() `method`

##### Summary

Automatically assigns a status to this result which is determined by the statuses of all its related steps.

##### Returns

The updated result.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-DetermineStatusFromStepsAsync'></a>
### DetermineStatusFromStepsAsync() `method`

##### Summary

Asynchronously assigns a status to this result which is determined by the statuses of all its related steps.

##### Returns

The updated result.

##### Parameters

This method has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Update-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### Update(data) `method`

##### Summary

Updates this test result with new data.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update this result with. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Update-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean-'></a>
### Update(data,replace) `method`

##### Summary

Updates this test result with new data, and optionally replaces keywords and properties.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update this result with. |
| replace | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to fully replace this result's keywords and properties with the given data instead of merging them. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-UpdateAsync-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### UpdateAsync(data) `method`

##### Summary

Asynchronously updates this test result with new data.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update this result with. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-UpdateAsync-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean-'></a>
### UpdateAsync(data,replace) `method`

##### Summary

Asynchronously updates this test result with new data, and optionally replaces keywords and properties.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update this result with. |
| replace | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to fully replace this result's keywords and properties with the given data instead of merging them. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep'></a>
## ITestStep `type`

##### Namespace

NationalInstruments.SystemLink.Clients.TestMonitor

##### Summary

Represents a Test Monitor step, which corresponds to a single test, test grouping, comparison, or action.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-Data'></a>
### Data `property`

##### Summary

Gets the user-defined data fields associated with this step.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-ParentId'></a>
### ParentId `property`

##### Summary

The [StepId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StepId 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.StepId') value of this step's parent, or null if this step is top-level.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-ResultId'></a>
### ResultId `property`

##### Summary

The [Id](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Id 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.Id') value of this step's associated test result.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-UpdatedAt'></a>
### UpdatedAt `property`

##### Summary

Gets the time at which this step was most recently updated.

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-CreateStep-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### CreateStep(data) `method`

##### Summary

Creates a new step as a child of this step.

##### Returns

The created test step.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | Data elements describing the step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-CreateStepAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### CreateStepAsync(data) `method`

##### Summary

Asynchronously creates a new step as a child of this step.

##### Returns

The created test step.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | Data elements describing the step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-CreateSteps-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}-'></a>
### CreateSteps(data) `method`

##### Summary

Creates multiple new steps as a child of this step.

##### Returns

The created test steps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}') | Multiple sets of data elements, each describing a single step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` contains a null element. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-CreateStepsAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}-'></a>
### CreateStepsAsync(data) `method`

##### Summary

Asynchronously creates multiple new steps as a child of this step.

##### Returns

The created test steps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}') | Multiple sets of data elements, each describing a single step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` contains a null element. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-Update-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### Update(data) `method`

##### Summary

Updates this test step with new data.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | The new data to update this step with. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-ITestStep-UpdateAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### UpdateAsync(data) `method`

##### Summary

Asynchronously updates this test step with new data.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | The new data to update this step with. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='T-NationalInstruments-SystemLink-Clients-TestMonitor-NamedValue'></a>
## NamedValue `type`

##### Namespace

NationalInstruments.SystemLink.Clients.TestMonitor

##### Summary

Represents a single named JSON value.

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-NamedValue-#ctor-System-String,System-Object-'></a>
### #ctor(name,value) `constructor`

##### Summary

Initializes a named value from a name and a value.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| name | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The name of this named value. |
| value | [System.Object](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Object 'System.Object') | The value to log. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `name` or `value` is null. |

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-NamedValue-Name'></a>
### Name `property`

##### Summary

The name associated with this logged value.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-NamedValue-Value'></a>
### Value `property`

##### Summary

The JSON value, as a plain object.

<a name='T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData'></a>
## ResultData `type`

##### Namespace

NationalInstruments.SystemLink.Clients.TestMonitor

##### Summary

The data associated with a single test result. A test result corresponds to one test run or sequence.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-FileIds'></a>
### FileIds `property`

##### Summary

A list of SystemLink File service IDs representing files associated with this result.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-HostName'></a>
### HostName `property`

##### Summary

The hostname of the system upon which this test result was executed.
If not provided, this value will automatically default to the current system's hostname.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Keywords'></a>
### Keywords `property`

##### Summary

A list of user-customizable queryable strings attached to this result.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Operator'></a>
### Operator `property`

##### Summary

An identifier for the individual or mechanism that is executing the test.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Product'></a>
### Product `property`

##### Summary

The type of unit under test.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-ProgramName'></a>
### ProgramName `property`

##### Summary

The name of the test program, bucket, or sequence which produced this result.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Properties'></a>
### Properties `property`

##### Summary

A set of user-customizable queryable key-value-pairs attached to this result.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-SerialNumber'></a>
### SerialNumber `property`

##### Summary

An identifier for the specific instance of the unit under test.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-StartedAt'></a>
### StartedAt `property`

##### Summary

The time and date at which this test began executing. If not provided, this value is automatically determined by SystemLink.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-Status'></a>
### Status `property`

##### Summary

Represents the current execution state of this result.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-SystemId'></a>
### SystemId `property`

##### Summary

A unique identifier of the system upon which this test result was executed.
In the case of a SystemLink managed system, this should be the system's Minion ID.
If not provided, this value will automatically default to the Minion ID if the current system
is registered.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-TotalTimeInSeconds'></a>
### TotalTimeInSeconds `property`

##### Summary

The total time, in seconds, that this test was executing for.
If not provided, this value is automatically determined by SystemLink.

<a name='T-NationalInstruments-SystemLink-Clients-TestMonitor-Status'></a>
## Status `type`

##### Namespace

NationalInstruments.SystemLink.Clients.TestMonitor

##### Summary

Represents the current state of a test result or step.

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-Status-#ctor-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-'></a>
### #ctor(statusType) `constructor`

##### Summary

Constructs a Status from a [StatusType](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType'). The [StatusName](#P-NationalInstruments-SystemLink-Clients-TestMonitor-Status-StatusName 'NationalInstruments.SystemLink.Clients.TestMonitor.Status.StatusName') value is automatically determined.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| statusType | [NationalInstruments.SystemLink.Clients.TestMonitor.StatusType](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType') | The [StatusType](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType') to use. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-Status-#ctor-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType,System-String-'></a>
### #ctor(statusType,statusName) `constructor`

##### Summary

Constructs a Status with a provided [StatusType](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType'), plus an overriding descriptive name.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| statusType | [NationalInstruments.SystemLink.Clients.TestMonitor.StatusType](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType') | The [StatusType](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType') representing this status. |
| statusName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The override string name to use. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-Status-#ctor-System-String-'></a>
### #ctor(statusName) `constructor`

##### Summary

Constructs a custom status given a user-defined string.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| statusName | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The user-defined name of the status. |

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-Status-StatusName'></a>
### StatusName `property`

##### Summary

A descriptive string representing this status.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-Status-StatusType'></a>
### StatusType `property`

##### Summary

The [StatusType](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType') representing this status.

<a name='T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType'></a>
## StatusType `type`

##### Namespace

NationalInstruments.SystemLink.Clients.TestMonitor

##### Summary

Represents the current state of a test result or step.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Custom'></a>
### Custom `constants`

##### Summary

Used to represent a state which is not represented by any other [StatusType](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType').

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Done'></a>
### Done `constants`

##### Summary

Represents a generic completion state for a test or setup action.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Errored'></a>
### Errored `constants`

##### Summary

Represents a test which failed to execute due to an error.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Failed'></a>
### Failed `constants`

##### Summary

Represents a test which has completed and failed.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Looping'></a>
### Looping `constants`

##### Summary

Represents a test that is waiting to be re-executed in some control flows.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Passed'></a>
### Passed `constants`

##### Summary

Represents a test which has completed and passed.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Running'></a>
### Running `constants`

##### Summary

Represents a test which is currently executing.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Skipped'></a>
### Skipped `constants`

##### Summary

Represents a test that was acknowledged but not executed.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Terminated'></a>
### Terminated `constants`

##### Summary

Represents a test which was manually stopped during execution.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-TimedOut'></a>
### TimedOut `constants`

##### Summary

Represents a test which was set to [Running](#F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Running 'NationalInstruments.SystemLink.Clients.TestMonitor.StatusType.Running'), but
was not updated for over 24 hours, and therefore is assumed to have stopped executing.

<a name='F-NationalInstruments-SystemLink-Clients-TestMonitor-StatusType-Waiting'></a>
### Waiting `constants`

##### Summary

Represents a test which is waiting for some event to occur before it can begin executing.

<a name='T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData'></a>
## StepData `type`

##### Namespace

NationalInstruments.SystemLink.Clients.TestMonitor

##### Summary

Represents a single test, test grouping, comparison, or action.

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes the data members of a step.

##### Parameters

This constructor has no parameters.

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-#ctor-System-String,System-Guid,System-String-'></a>
### #ctor(stepId,resultId,parentId) `constructor`

##### Summary

Initializes the data members of a step along with the step's identifiers.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| stepId | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The [StepId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StepId 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.StepId') of this step. |
| resultId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The [Id](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Id 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.Id') of this step's associated result. |
| parentId | [System.String](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.String 'System.String') | The [StepId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StepId 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.StepId') of this step's parent, or null if this step has no parent. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `stepId` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `stepId` or `resultId` is empty. |

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-DataModel'></a>
### DataModel `property`

##### Summary

A string name indicating the expected keys in [Parameters](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Parameters 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.Parameters')

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Inputs'></a>
### Inputs `property`

##### Summary

A collection of named JSON values which were passed to this test.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Name'></a>
### Name `property`

##### Summary

The name of this step.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Outputs'></a>
### Outputs `property`

##### Summary

A collection of named JSON values which were logged by this test.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Parameters'></a>
### Parameters `property`

##### Summary

A set of key-value-pair dictionaries used for storing measurements or other user-customized test data.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-ParentId'></a>
### ParentId `property`

##### Summary

The [StepId](#P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StepId 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData.StepId') value of this step's direct parent, or null, if no such parent exists.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-ResultId'></a>
### ResultId `property`

##### Summary

The [Id](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ITestResult-Id 'NationalInstruments.SystemLink.Clients.TestMonitor.ITestResult.Id') value of this step's associated result.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StartedAt'></a>
### StartedAt `property`

##### Summary

The time and date at which this test began executing.
If not provided, this value is automatically determined by SystemLink.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Status'></a>
### Status `property`

##### Summary

Represents the current execution state of this step.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StepId'></a>
### StepId `property`

##### Summary

A string used to uniquely identify this step among the other steps associated with a test result.
If not provided, SystemLink will determine this identifier automatically. Most users should not provide
this value themselves. Some exceptions include users who are uploading test data to SystemLink where data elements
already have predefined unique identifiers.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-StepType'></a>
### StepType `property`

##### Summary

The type of test or action that this step represents.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-Text'></a>
### Text `property`

##### Summary

A user-customizable string field used for storing any text data associated with this test.
For instance, this may be used for storing a stacktrace, or a test string.

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-TotalTimeInSeconds'></a>
### TotalTimeInSeconds `property`

##### Summary

The total time, in seconds, that this test was executing for.
If not provided, this value is automatically determined by SystemLink.

<a name='T-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager'></a>
## TestDataManager `type`

##### Namespace

NationalInstruments.SystemLink.Clients.TestMonitor

##### Summary

Represents common operations on test data over HTTP.

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-#ctor'></a>
### #ctor() `constructor`

##### Summary

Initializes a new test data manager which will communicate over HTTP using the configuration provided by SystemLink Client.
The system must be either be registered to a SystemLink Server, or it must be a SystemLink server itself.

##### Parameters

This constructor has no parameters.

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the current system cannot communicate with a SystemLink Server,
or if the configuration provided by SystemLink Client cannot be found. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-#ctor-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration-'></a>
### #ctor(configuration) `constructor`

##### Summary

Initializes a new test data manager which will communicate over HTTP using the configuration provided by `configuration`.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| configuration | [NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration](#T-NationalInstruments-SystemLink-Clients-Core-IHttpConfiguration 'NationalInstruments.SystemLink.Clients.Core.IHttpConfiguration') | Specifies the web server, authentication, and metadata to use for communication. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `configuration` is null. |

<a name='P-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-AutoUpdateTotalTime'></a>
### AutoUpdateTotalTime `property`

##### Summary

Indicates whether or not to auto-calculate results' [TotalTimeInSeconds](#P-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-TotalTimeInSeconds 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData.TotalTimeInSeconds') property when creating or updating steps.

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateResult-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### CreateResult(resultData) `method`

##### Summary

Creates a test result from its associated data.

##### Returns

The created test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | Data elements describing the result to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if [ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateResultAsync-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### CreateResultAsync(resultData) `method`

##### Summary

Asynchronously creates a test result from its associated data.

##### Returns

The created test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | Data elements describing the result to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if [ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateStep-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### CreateStep(data) `method`

##### Summary

Creates a new step by ID.

##### Returns

The created test step.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | Data elements describing the step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` does not have a Result ID. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateStepAsync-NationalInstruments-SystemLink-Clients-TestMonitor-StepData-'></a>
### CreateStepAsync(data) `method`

##### Summary

Asynchronously creates a new step by ID.

##### Returns

The created test step.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [NationalInstruments.SystemLink.Clients.TestMonitor.StepData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-StepData 'NationalInstruments.SystemLink.Clients.TestMonitor.StepData') | Data elements describing the step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` does not have a Result ID. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateSteps-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}-'></a>
### CreateSteps(data) `method`

##### Summary

Creates multiple new steps by ID.

##### Returns

The created test steps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}') | Multiple sets of data elements, each describing a single step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` contains a null element, or contains an element without a result ID. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-CreateStepsAsync-System-Collections-Generic-IEnumerable{NationalInstruments-SystemLink-Clients-TestMonitor-StepData}-'></a>
### CreateStepsAsync(data) `method`

##### Summary

Asynchronously creates multiple new steps by ID.

##### Returns

The created test steps.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| data | [System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Collections.Generic.IEnumerable 'System.Collections.Generic.IEnumerable{NationalInstruments.SystemLink.Clients.TestMonitor.StepData}') | Multiple sets of data elements, each describing a single step to create. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `data` is null. |
| [System.ArgumentException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentException 'System.ArgumentException') | if `data` contains a null element, or contains an element without a result ID. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-UpdateResult-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### UpdateResult(resultId,resultData) `method`

##### Summary

Updates a test result by ID with new data.

##### Returns

The updated test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The ID of the result to update. |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update `resultId` with. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-UpdateResult-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean-'></a>
### UpdateResult(resultId,resultData,replace) `method`

##### Summary

Updates a test result by ID with new data, and optionally replaces keywords and properties.

##### Returns

The updated test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The ID of the result to update. |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update `resultData` with. |
| replace | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to fully replace `resultId`'s keywords and properties with the given data instead of merging them. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-UpdateResultAsync-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData-'></a>
### UpdateResultAsync(resultId,resultData) `method`

##### Summary

Asynchronously updates a test result by ID with new data.

##### Returns

The updated test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The ID of the result to update. |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update `resultId` with. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |

<a name='M-NationalInstruments-SystemLink-Clients-TestMonitor-TestDataManager-UpdateResultAsync-System-Guid,NationalInstruments-SystemLink-Clients-TestMonitor-ResultData,System-Boolean-'></a>
### UpdateResultAsync(resultId,resultData,replace) `method`

##### Summary

Asynchronously updates a test result by ID with new data, and optionally replaces keywords and properties.

##### Returns

The updated test result.

##### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| resultId | [System.Guid](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Guid 'System.Guid') | The ID of the result to update. |
| resultData | [NationalInstruments.SystemLink.Clients.TestMonitor.ResultData](#T-NationalInstruments-SystemLink-Clients-TestMonitor-ResultData 'NationalInstruments.SystemLink.Clients.TestMonitor.ResultData') | The new data to update `resultData` with. |
| replace | [System.Boolean](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.Boolean 'System.Boolean') | Whether to fully replace `resultId`'s keywords and properties with the given data instead of merging them. |

##### Exceptions

| Name | Description |
| ---- | ----------- |
| [System.ArgumentNullException](http://msdn.microsoft.com/query/dev14.query?appId=Dev14IDEF1&l=EN-US&k=k:System.ArgumentNullException 'System.ArgumentNullException') | if `resultData` is null. |
| [NationalInstruments.SystemLink.Clients.Core.ApiException](#T-NationalInstruments-SystemLink-Clients-Core-ApiException 'NationalInstruments.SystemLink.Clients.Core.ApiException') | if the Test Monitor API call fails. |
