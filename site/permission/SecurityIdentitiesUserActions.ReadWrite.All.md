# SecurityIdentitiesUserActions.ReadWrite.All

> Allows the app to read and write identity security available user actions on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesUserActions.ReadWrite.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read and perform all identity security available user actions
- Description: Allows the app to read and write identity security available user actions without a signed-in user.
- ID: b4146a3a-dd4f-4af4-8d91-7cc0eef3d041
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and perform identity security available user actions
- Description: Allows the app to read and write identity security available user actions on behalf of the signed-in user.
- ID: bf230e97-1957-4df6-b3f6-57f9029eacdf
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/security/identities/remediationActions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
