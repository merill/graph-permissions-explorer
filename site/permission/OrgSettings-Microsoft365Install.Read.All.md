# OrgSettings-Microsoft365Install.Read.All

> Allows the app to read organization-wide Microsoft 365 apps installation settings on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/OrgSettings-Microsoft365Install.Read.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read organization-wide Microsoft 365 apps installation settings
- Description: Allows the app to read organization-wide Microsoft 365 apps installation settings, without a signed-in user.
- ID: 6cdf1fb1-b46f-424f-9493-07247caa22e2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read organization-wide Microsoft 365 apps installation settings
- Description: Allows the app to read organization-wide Microsoft 365 apps installation settings on behalf of the signed-in user.
- ID: 8cbdb9f6-9c2e-451a-814d-ec606e5d0212
- Admin consent required: Yes
- Microsoft privilege level: 2 (Medium)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/microsoft365Apps/installationOptions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
