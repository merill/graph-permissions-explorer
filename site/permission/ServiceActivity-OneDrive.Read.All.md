# ServiceActivity-OneDrive.Read.All

> Allows the app to read all One Drive service activity, on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/ServiceActivity-OneDrive.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all One Drive service activity
- Description: Allows the app to read all One Drive service activity, without a signed-in user.
- ID: 57b4f899-b8c5-47c7-bdd3-c410c55602b7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all One Drive service activity
- Description: Allows the app to read all One Drive service activity, on behalf of the signed-in user.
- ID: 347e3c16-30f3-4ac7-9b52-fc3c053de9c9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/reports/serviceActivity/getDeviceMetricsForOneDriveForBusinessBydownloadOnlineOnlyFiles(inclusiveStartDateTime={id},exclusiveEndDateTime={id},aggregationIntervalInMinutes={id})` | beta | Application, Delegated | Application, Delegated |  |  |
