# LockboxSettings.Read.All

> Allows the app to read lockbox configuration settings on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/LockboxSettings.Read.All.html
Data checked: 2026-12-06

## Permission types


### Delegated

- Display name: Read lockbox settings
- Description: Allows the app to read lockbox configuration settings on behalf of the signed-in user
- ID: 2ea429a7-d1fa-4f96-b451-e91ecc5e5fe2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/lockbox/settings` | beta | Delegated | Delegated |  |  |
