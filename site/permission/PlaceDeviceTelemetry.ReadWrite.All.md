# PlaceDeviceTelemetry.ReadWrite.All

> Allows the app to read and write telemetry for all workplace devices, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/PlaceDeviceTelemetry.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read and write telemetry for all workplace devices.
- Description: Allows the app to read and write telemetry for all workplace devices, without a signed-in user.
- ID: 27fc435f-44e2-4b30-bf3c-e0ce74aed618
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/workplace/sensorDevices/ingestRawTelemetry` | beta | Application |  |  |  |
| POST | `/workplace/sensorDevices/ingestTelemetry` | beta | Application | Application |  |  |

## Data it exposes

- [workplaceSensor](https://learn.microsoft.com/graph/api/resources/workplacesensor?view=graph-rest-1.0)
- [workplaceSensorDeviceTelemetry](https://learn.microsoft.com/graph/api/resources/workplacesensordevicetelemetry?view=graph-rest-1.0)
