# TeamworkDevice.ReadWrite.All

> Allow the app to read and write the management data for Teams devices on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkDevice.ReadWrite.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read and write Teams devices
- Description: Allow the app to read and write the management data for Teams devices, without a signed-in user.
- ID: 79c02f5b-bd4f-4713-bc2c-a8a4a66e127b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write Teams devices
- Description: Allow the app to read and write the management data for Teams devices on behalf of the signed-in user.
- ID: ddd97ecb-5c31-43db-a235-0ee20e635c40
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/devices` | beta | Application, Delegated |  | TeamworkDevice.Read.All (Application) | Get-MgBetaTeamworkDevice |
| GET | `/teamwork/devices/{id}` | beta | Application, Delegated |  | TeamworkDevice.Read.All (Application) | Get-MgBetaTeamworkDevice |
| GET | `/teamwork/devices/{id}/activity` | beta | Application, Delegated |  | TeamworkDevice.Read.All (Application) | Get-MgBetaTeamworkDeviceActivity |
| GET | `/teamwork/devices/{id}/configuration` | beta | Application, Delegated |  | TeamworkDevice.Read.All (Application) | Get-MgBetaTeamworkDeviceConfiguration |
| GET | `/teamwork/devices/{id}/health` | beta | Application, Delegated |  | TeamworkDevice.Read.All (Application) | Get-MgBetaTeamworkDeviceHealth |
| GET | `/teamwork/devices/{id}/operations` | beta | Application, Delegated |  | TeamworkDevice.Read.All (Application) | Get-MgBetaTeamworkDeviceOperation |
| GET | `/teamwork/devices/{id}/operations/{id}` | beta | Application, Delegated |  | TeamworkDevice.Read.All (Application) | Get-MgBetaTeamworkDeviceOperation |
| POST | `/teamwork/devices/{id}/restart` | beta | Application, Delegated | Application, Delegated |  | Restart-MgBetaTeamworkDevice |
| POST | `/teamwork/devices/{id}/runDiagnostics` | beta | Application, Delegated | Application, Delegated |  | Start-MgBetaTeamworkDeviceDiagnostic |
| POST | `/teamwork/devices/{id}/updateSoftware` | beta | Application, Delegated | Application, Delegated |  | Update-MgBetaTeamworkDeviceSoftware |

## Data it exposes

- [teamworkDevice](https://learn.microsoft.com/graph/api/resources/teamworkdevice?view=graph-rest-1.0)
- [teamworkDeviceActivity](https://learn.microsoft.com/graph/api/resources/teamworkdeviceactivity?view=graph-rest-1.0)
- [teamworkDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/teamworkdeviceconfiguration?view=graph-rest-1.0)
- [teamworkDeviceHealth](https://learn.microsoft.com/graph/api/resources/teamworkdevicehealth?view=graph-rest-1.0)
- [teamworkDeviceOperation](https://learn.microsoft.com/graph/api/resources/teamworkdeviceoperation?view=graph-rest-1.0)
