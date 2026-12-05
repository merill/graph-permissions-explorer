# DeviceManagementScripts.Read.All

> Allows the app to read Microsoft Intune device compliance scripts, device management scripts, device shell scripts, device custom attribute shell scripts and device health scripts on behalf of the signed in user.

Source: https://graphpermissions.merill.net/permission/DeviceManagementScripts.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read Microsoft Intune Scripts
- Description: Allows the app to read Microsoft Intune device compliance scripts, device management scripts, device shell scripts, device custom attribute shell scripts and device health scripts, without a signed-in user.
- ID: c7a5be92-2b3d-4540-8a67-c96dcaae8b43
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Microsoft Intune Scripts
- Description: Allows the app to read Microsoft Intune device compliance scripts, device management scripts, device shell scripts, device custom attribute shell scripts and device health scripts on behalf of the signed in user.
- ID: d32381d8-ee89-4220-9c83-b672aa68d404
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (31)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/deviceManagement/deviceComplianceScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceComplianceScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceCustomAttributeShellScripts/{id}/userRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) |  |
| GET | `/deviceManagement/deviceHealthScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScript |
| GET | `/deviceManagement/deviceHealthScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScript |
| GET | `/deviceManagement/deviceHealthScripts/{id}/assignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptAssignment |
| GET | `/deviceManagement/deviceHealthScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptDeviceRunState |
| POST | `/deviceManagement/deviceHealthScripts/{id}/getGlobalScriptHighestAvailableVersion` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptGlobalScriptHighestAvailableVersion |
| GET | `/deviceManagement/deviceHealthScripts/{id}/getRemediationHistory` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptRemediationHistory |
| GET | `/deviceManagement/deviceHealthScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptRunSummary |
| GET | `/deviceManagement/deviceHealthScripts/areGlobalScriptsAvailable` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Invoke-MgBetaIsDeviceManagementDeviceHealthScriptGlobalScriptAvailable |
| GET | `/deviceManagement/deviceHealthScripts/getRemediationSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceHealthScriptRemediationSummary |
| GET | `/deviceManagement/deviceManagementScripts` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementScript |
| GET | `/deviceManagement/deviceManagementScripts/{id}` | beta | Application, Delegated |  |  | Get-MgBetaDeviceManagementScript |
| GET | `/deviceManagement/deviceManagementScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptDeviceRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptGroupAssignment |
| GET | `/deviceManagement/deviceManagementScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptRunSummary |
| GET | `/deviceManagement/deviceManagementScripts/{id}/userRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunState |
| GET | `/deviceManagement/deviceManagementScripts/{id}/userRunStates/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementScriptUserRunStateDeviceRunState |
| GET | `/deviceManagement/deviceShellScripts` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScript |
| GET | `/deviceManagement/deviceShellScripts/{id}` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScript |
| GET | `/deviceManagement/deviceShellScripts/{id}/deviceRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptDeviceRunState |
| GET | `/deviceManagement/deviceShellScripts/{id}/groupAssignments` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptGroupAssignment |
| GET | `/deviceManagement/deviceShellScripts/{id}/runSummary` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptRunSummary |
| GET | `/deviceManagement/deviceShellScripts/{id}/userRunStates` | beta | Application, Delegated |  | DeviceManagementConfiguration.ReadWrite.All (Application), DeviceManagementConfiguration.Read.All (Delegated) | Get-MgBetaDeviceManagementDeviceShellScriptUserRunState |

## Data it exposes

- [deviceComplianceScript](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecompliancescript?view=graph-rest-1.0)
- [deviceCustomAttributeShellScript](https://learn.microsoft.com/graph/api/resources/intune-devices-devicecustomattributeshellscript?view=graph-rest-1.0)
- [deviceHealthScript](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscript?view=graph-rest-1.0)
- [deviceHealthScriptAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptassignment?view=graph-rest-1.0)
- [deviceHealthScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptdevicestate?view=graph-rest-1.0)
- [deviceHealthScriptRemediationHistory](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptremediationhistory?view=graph-rest-1.0)
- [deviceHealthScriptRemediationSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptremediationsummary?view=graph-rest-1.0)
- [deviceHealthScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicehealthscriptrunsummary?view=graph-rest-1.0)
- [deviceManagementScriptDeviceState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptdevicestate?view=graph-rest-1.0)
- [deviceManagementScriptGroupAssignment](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptgroupassignment?view=graph-rest-1.0)
- [deviceManagementScriptRunSummary](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptrunsummary?view=graph-rest-1.0)
- [deviceManagementScriptUserState](https://learn.microsoft.com/graph/api/resources/intune-devices-devicemanagementscriptuserstate?view=graph-rest-1.0)
- [deviceShellScript](https://learn.microsoft.com/graph/api/resources/intune-devices-deviceshellscript?view=graph-rest-1.0)
- [intune-devices-globaldevicehealthscriptstate](https://learn.microsoft.com/graph/api/resources/intune-devices-globaldevicehealthscriptstate?view=graph-rest-1.0)
- [deviceManagementScript](https://learn.microsoft.com/graph/api/resources/intune-shared-devicemanagementscript?view=graph-rest-1.0)
