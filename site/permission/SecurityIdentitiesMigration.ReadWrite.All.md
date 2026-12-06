# SecurityIdentitiesMigration.ReadWrite.All

> Allows the app to read and write identity security sensor migration on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesMigration.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write all identity security sensor migration
- Description: Allows the app to read and write identity security sensor migration without a signed-in user.
- ID: afd28a5a-707f-4edf-85c2-c446291e63da
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write identity security sensor migration
- Description: Allows the app to read and write identity security sensor migration on behalf of the signed-in user.
- ID: 741a6ef0-37e6-4b0a-9178-133d94fbc46e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/security/identities/sensorMigration/migrate` | beta | Application, Delegated | Application, Delegated |  | Move-MgBetaSecurityIdentitySensorMigration |

## Data it exposes

- [migrateSensorsResult](https://learn.microsoft.com/graph/api/resources/security-migratesensorsresult?view=graph-rest-1.0)
