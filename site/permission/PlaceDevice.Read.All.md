# PlaceDevice.Read.All

> Allows the app to read all workplace devices, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PlaceDevice.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all workplace devices
- Description: Allows the app to read all workplace devices, without a signed-in user.
- ID: 8b724a84-ceac-4fd9-897e-e31ba8f2d7a3
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all workplace devices
- Description: Allows the app to read all workplace devices, on behalf of the signed-in user.
- ID: 4c7f93d2-6b0b-4e05-91aa-87842f0a2142
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/workplace/sensorDevices` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/workplace/sensorDevices(deviceId='{id}')` | beta | Application, Delegated |  |  |  |
| GET | `/workplace/sensorDevices/{id}` | beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [workplaceSensorDevice](https://learn.microsoft.com/graph/api/resources/workplacesensordevice?view=graph-rest-1.0)
