# LockboxRequest.ReadWrite.All

> Allows the app to read and manage lockbox requests on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/LockboxRequest.ReadWrite.All.html
Data checked: 2026-12-10

## Permission types


### Delegated

- Display name: Read and manage lockbox requests
- Description: Allows the app to read and manage lockbox requests on behalf of the signed-in user
- ID: 524d6259-f823-43c4-964a-97e3b8ddb56c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (4)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/lockbox/requests/{id}/approve` | beta | Delegated | Delegated |  |  |
| POST | `/security/lockbox/requests/{id}/approve` | beta | Delegated | Delegated |  |  |
| GET | `/security/lockbox/requests/{id}/deny` | beta | Delegated | Delegated |  |  |
| POST | `/security/lockbox/requests/{id}/deny` | beta | Delegated | Delegated |  |  |
