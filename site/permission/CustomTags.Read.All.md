# CustomTags.Read.All

> Read custom tags data on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/CustomTags.Read.All.html
Data checked: 2026-12-10

## Permission types

### Application

- Display name: Read all custom tags data
- Description: Read custom tags data, without a signed-in user
- ID: ab8a5872-7c88-47a6-8141-7becce939190
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all custom tags data
- Description: Read custom tags data on behalf of the signed-in user
- ID: de6ea87d-10bd-467c-8682-d525a0c61b89
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/userTags` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/userTags/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
