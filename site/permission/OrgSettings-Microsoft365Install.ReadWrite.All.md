# OrgSettings-Microsoft365Install.ReadWrite.All

> Allows the app to read and write organization-wide Microsoft 365 apps installation settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-Microsoft365Install.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and write organization-wide Microsoft 365 apps installation settings
- Description: Allows the app to read and write organization-wide Microsoft 365 apps installation settings, without a signed-in user.
- ID: 83f7232f-763c-47b2-a097-e35d2cbe1da5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write organization-wide Microsoft 365 apps installation settings
- Description: Allows the app to read and write organization-wide Microsoft 365 apps installation settings on behalf of the signed-in user.
- ID: 1ff35e91-19eb-42d8-aa2d-cc9891127ae5
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/microsoft365Apps/installationOptions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/admin/microsoft365Apps/installationOptions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
