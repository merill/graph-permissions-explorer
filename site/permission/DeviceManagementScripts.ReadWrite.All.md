# DeviceManagementScripts.ReadWrite.All

> Allows the app to read and write Microsoft Intune device compliance scripts, device management scripts, device shell scripts, device custom attribute shell scripts and device health scripts on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/DeviceManagementScripts.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write Microsoft Intune Scripts
- Description: Allows the app to read and write Microsoft Intune device compliance scripts, device management scripts, device shell scripts, device custom attribute shell scripts and device health scripts, without a signed-in user.
- ID: 9255e99d-faf5-445e-bbf7-cb71482737c4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Microsoft Intune Scripts
- Description: Allows the app to read and write Microsoft Intune device compliance scripts, device management scripts, device shell scripts, device custom attribute shell scripts and device health scripts on behalf of the signed in user.
- ID: 8b9d79d0-ad75-4566-8619-f7500ecfcebe
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (54)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/deviceManagement/deviceComplianceScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceComplianceScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceComplianceScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceComplianceScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceComplianceScripts/{id}/assign` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| POST | `/deviceManagement/deviceCustomAttributeShellScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| PATCH | `/deviceManagement/deviceCustomAttributeShellScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| DELETE | `/deviceManagement/deviceCustomAttributeShellScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| POST | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/assign` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/userRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceHealthScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScript |
| POST | `/deviceManagement/deviceHealthScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | New-MgBetaDeviceManagementDeviceHealthScript |
| GET | `/deviceManagement/deviceHealthScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScript |
| PATCH | `/deviceManagement/deviceHealthScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Update-MgBetaDeviceManagementDeviceHealthScript |
| DELETE | `/deviceManagement/deviceHealthScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Remove-MgBetaDeviceManagementDeviceHealthScript |
| POST | `/deviceManagement/deviceHealthScripts/{id}/assign` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Set-MgBetaDeviceManagementDeviceHealthScript |
| GET | `/deviceManagement/deviceHealthScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptAssignment |
| GET | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptDeviceRunState |
| POST | `/deviceManagement/deviceHealthScripts/{id}/getGlobalScriptHighestAvailableVersion` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptGlobalScriptHighestAvailableVersion |
| GET | `/deviceManagement/deviceHealthScripts/{id}/getRemediationHistory` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptRemediationHistory |
| GET | `/deviceManagement/deviceHealthScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptRunSummary |
| POST | `/deviceManagement/deviceHealthScripts/{id}/updateGlobalScript` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Update-MgBetaDeviceManagementDeviceHealthScriptGlobalScript |
| GET | `/deviceManagement/deviceHealthScripts/areGlobalScriptsAvailable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaIsDeviceManagementDeviceHealthScriptGlobalScriptAvailable |
| POST | `/deviceManagement/deviceHealthScripts/enableGlobalScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Enable-MgBetaDeviceManagementDeviceHealthScriptGlobalScript |
| POST | `/devicemanagement/devicehealthscripts/extractParametersFromScript` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/deviceManagement/deviceHealthScripts/getRemediationSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptRemediationSummary |
| GET | `/deviceManagement/deviceManagementScripts` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementScript |
| POST | `/deviceManagement/deviceManagementScripts` | beta | Application, Delegated |  |  | New-MgBetaDeviceManagementScript |
| GET | `/deviceManagement/deviceManagementScripts/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementScript |
| PATCH | `/deviceManagement/deviceManagementScripts/{id}` | beta | Application, Delegated |  |  | Update-MgBetaDeviceManagementScript |
| DELETE | `/deviceManagement/deviceManagementScripts/{id}` | beta | Application, Delegated |  |  | Remove-MgBetaDeviceManagementScript |
| POST | `/deviceManagement/deviceManagementScripts/{id}/assign` | beta | Application, Delegated |  |  | Set-MgBetaDeviceManagementScript |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptDeviceRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptGroupAssignment |
| GET | `/deviceManagement/deviceManagementScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptRunSummary |
| GET | `/deviceManagement/deviceManagementScripts/{id}/userRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunStateDeviceRunState |
| GET | `/deviceManagement/deviceShellScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScript |
| POST | `/deviceManagement/deviceShellScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | New-MgBetaDeviceManagementDeviceShellScript |
| GET | `/deviceManagement/deviceShellScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScript |
| PATCH | `/deviceManagement/deviceShellScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Update-MgBetaDeviceManagementDeviceShellScript |
| DELETE | `/deviceManagement/deviceShellScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Remove-MgBetaDeviceManagementDeviceShellScript |
| POST | `/deviceManagement/deviceShellScripts/{id}/assign` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application) | Set-MgBetaDeviceManagementDeviceShellScript |
| GET | `/deviceManagement/deviceShellScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptDeviceRunState |
| GET | `/deviceManagement/deviceShellScripts/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptGroupAssignment |
| GET | `/deviceManagement/deviceShellScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptRunSummary |
| GET | `/deviceManagement/deviceShellScripts/{id}/userRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptUserRunState |

## Data it exposes

- [deviceComplianceScript](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescript?view=graph-rest-1.0)
- [deviceCustomAttributeShellScript](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecustomattributeshellscript?view=graph-rest-1.0)
- [intune-devices-devicecustomattributevaluetype](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecustomattributevaluetype?view=graph-rest-1.0)
- [deviceHealthScript](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscript?view=graph-rest-1.0)
- [deviceHealthScriptAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptassignment?view=graph-rest-1.0)
- [deviceHealthScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptdevicestate?view=graph-rest-1.0)
- [deviceHealthScriptParameter](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptparameter?view=graph-rest-1.0)
- [deviceHealthScriptRemediationHistory](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptremediationhistory?view=graph-rest-1.0)
- [deviceHealthScriptRemediationSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptremediationsummary?view=graph-rest-1.0)
- [deviceHealthScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptrunsummary?view=graph-rest-1.0)
- [intune-devices-devicehealthscripttype](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscripttype?view=graph-rest-1.0)
- [deviceManagementScriptAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptassignment?view=graph-rest-1.0)
- [deviceManagementScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptdevicestate?view=graph-rest-1.0)
- [deviceManagementScriptGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptgroupassignment?view=graph-rest-1.0)
- [deviceManagementScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptrunsummary?view=graph-rest-1.0)
- [deviceManagementScriptUserState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptuserstate?view=graph-rest-1.0)
- [deviceShellScript](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceshellscript?view=graph-rest-1.0)
- [intune-devices-globaldevicehealthscriptstate](https://learn.microsoft.com/graph/api/resources/intune-devices-globaldevicehealthscriptstate?view=graph-rest-1.0)
- [deviceManagementScript](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementscript?view=graph-rest-1.0)
- [intune-shared-runasaccounttype](https://learn.microsoft.com/graph/api/resources/intune-shared-runasaccounttype?view=graph-rest-1.0)
