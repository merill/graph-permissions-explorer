# LockboxSettings.ReadWrite.All

> Allows the app to read and modify lockbox configuration settings on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/LockboxSettings.ReadWrite.All.html
Data checked: 2026-12-08

## Permission types


### Delegated

- Display name: Read and write lockbox settings
- Description: Allows the app to read and modify lockbox configuration settings on behalf of the signed-in user
- ID: bdc52289-9ed7-4339-83ab-772ae618713c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/lockbox/settings` | beta | Delegated | Delegated |  |  |
| PATCH | `/security/lockbox/settings` | beta | Delegated | Delegated |  |  |
