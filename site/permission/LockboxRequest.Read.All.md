# LockboxRequest.Read.All

> Allows the app to read lockbox requests on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/LockboxRequest.Read.All.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read lockbox requests
- Description: Allows the app to read lockbox requests on behalf of the signed-in user
- ID: a368a3ce-713b-46d9-9c93-bb559acf38ca
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/lockbox/requests` | beta | Delegated | Delegated |  |  |
| GET | `/security/lockbox/requests/{id}` | beta | Delegated | Delegated |  |  |
