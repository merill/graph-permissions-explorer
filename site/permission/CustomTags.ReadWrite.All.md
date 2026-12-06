# CustomTags.ReadWrite.All

> Read and write custom tags data on behalf of the signed-in user

Source: https://graphpermissions.merill.net/permission/CustomTags.ReadWrite.All.html
Data checked: 2026-12-06

## Permission types

### Application

- Display name: Read and write custom tags data
- Description: Read and write custom tags data, without a signed-in user
- ID: 2f503208-e509-4e39-974c-8cc16e5785c9
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write custom tags data
- Description: Read and write custom tags data on behalf of the signed-in user
- ID: 2f1bbe0a-f34b-4efb-9edb-8db8dcb50eca
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (5)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/security/userTags` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/security/userTags` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/security/userTags/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| PATCH | `/security/userTags/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| DELETE | `/security/userTags/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
