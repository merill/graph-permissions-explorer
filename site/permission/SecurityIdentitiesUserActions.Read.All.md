# SecurityIdentitiesUserActions.Read.All

> Allows the app to read all the identity security available user actions of signed user

Source: https://graphpermissions.merill.net/permission/SecurityIdentitiesUserActions.Read.All.html
Data checked: 2026-12-05

## Permission types

### Application

- Display name: Read all identity security available user actions
- Description: Allows the app to read all the identity security available user actions without a signed-in user.
- ID: 3e5d0bee-973f-4736-a123-4e1ab146f3a8
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read identity security available user actions
- Description: Allows the app to read all the identity security available user actions of signed user
- ID: c7d0a939-da1c-4aca-80fa-d0a6cd924801
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/identities/supportedRemediationActions` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
