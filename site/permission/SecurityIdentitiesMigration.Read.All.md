# SecurityIdentitiesMigration.Read.All

> Allows the app to read all the identity security sensor migration information of signed user

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesMigration.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all identity security sensor migration
- Description: Allows the app to read all the identity security sensor migration information without a signed-in user.
- ID: b018cc1c-c680-4e91-bb6e-462ee243fdb5
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity security sensor migration
- Description: Allows the app to read all the identity security sensor migration information of signed user
- ID: 63595162-fcc0-4127-8b1e-bfe90b23a10e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/identities/sensorMigration` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaSecurityIdentitySensorMigration |

## Data it exposes

- [sensorMigration](https://learn.microsoft.com/graph/api/resources/security-sensormigration?view=graph-rest-1.0)
