# TeamworkDevice.Read.All

> Allow the app to read the management data for Teams devices on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/TeamworkDevice.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read Teams devices
- Description: Allow the app to read the management data for Teams devices, without a signed-in user.
- ID: 0591bafd-7c1c-4c30-a2a5-2b9aacb1dfe8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Teams devices
- Description: Allow the app to read the management data for Teams devices on behalf of the signed-in user.
- ID: b659488b-9d28-4208-b2be-1c6652b3c970
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (7)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/teamwork/devices` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamworkDevice |
| GET | `/teamwork/devices/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamworkDevice |
| GET | `/teamwork/devices/{id}/activity` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamworkDeviceActivity |
| GET | `/teamwork/devices/{id}/configuration` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamworkDeviceConfiguration |
| GET | `/teamwork/devices/{id}/health` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamworkDeviceHealth |
| GET | `/teamwork/devices/{id}/operations` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamworkDeviceOperation |
| GET | `/teamwork/devices/{id}/operations/{id}` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaTeamworkDeviceOperation |

## Data it exposes

- [teamworkDevice](https://learn.microsoft.com/graph/api/resources/teamworkdevice?view=graph-rest-1.0)
- [teamworkDeviceActivity](https://learn.microsoft.com/graph/api/resources/teamworkdeviceactivity?view=graph-rest-1.0)
- [teamworkDeviceConfiguration](https://learn.microsoft.com/graph/api/resources/teamworkdeviceconfiguration?view=graph-rest-1.0)
- [teamworkDeviceHealth](https://learn.microsoft.com/graph/api/resources/teamworkdevicehealth?view=graph-rest-1.0)
- [teamworkDeviceOperation](https://learn.microsoft.com/graph/api/resources/teamworkdeviceoperation?view=graph-rest-1.0)
