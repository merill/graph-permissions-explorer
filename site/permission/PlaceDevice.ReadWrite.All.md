# PlaceDevice.ReadWrite.All

> Allows the app to read and write all workplace devices, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/PlaceDevice.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all workplace devices
- Description: Allows the app to read and write all workplace devices, without a signed-in user.
- ID: 2d510721-5c4e-43cd-bfdb-ac0f8819fb92
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all workplace devices
- Description: Allows the app to read and write all workplace devices, on behalf of the signed-in user.
- ID: eafd6a71-e95a-4f8a-bb6e-fb84ab7fbd9e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (10)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/workplace/sensorDevices` | beta | Application, Delegated |  | PlaceDevice.Read.All (Application) |  |
| POST | `/workplace/sensorDevices` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/workplace/sensorDevices(deviceId='{id}')` | beta | Application, Delegated |  |  |  |
| PATCH | `/workplace/sensorDevices(deviceId='{id}')` | beta | Application, Delegated |  |  |  |
| DELETE | `/workplace/sensorDevices(deviceId='{id}')` | beta | Application, Delegated |  |  |  |
| GET | `/workplace/sensorDevices/{id}` | beta | Application, Delegated |  | PlaceDevice.Read.All (Application) |  |
| PATCH | `/workplace/sensorDevices/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/workplace/sensorDevices/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/workplace/sensorDevices/ingestRawTelemetry` | beta | Application, Delegated |  |  |  |
| POST | `/workplace/sensorDevices/ingestTelemetry` | beta | Application, Delegated | Delegated | PlaceDeviceTelemetry.ReadWrite.All (Application) |  |

## Data it exposes

- [workplaceSensor](https://learn.microsoft.com/graph/api/resources/workplacesensor?view=graph-rest-1.0)
- [workplaceSensorDevice](https://learn.microsoft.com/graph/api/resources/workplacesensordevice?view=graph-rest-1.0)
- [workplaceSensorDeviceTelemetry](https://learn.microsoft.com/graph/api/resources/workplacesensordevicetelemetry?view=graph-rest-1.0)
