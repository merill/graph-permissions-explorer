# FileIngestionHybridOnboarding.Manage

> Allows the app to manage onboarding for a Hybrid Cloud tenant, without a signed-in user.

Source: https://graphpermissions.merill.net/permission/FileIngestionHybridOnboarding.Manage.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Manage onboarding for a Hybrid Cloud tenant
- Description: Allows the app to manage onboarding for a Hybrid Cloud tenant, without a signed-in user.
- ID: 766c601b-c009-4438-8290-c8b05fa00c4b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)


## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| POST | `/rp/onpremises/spoons/admin/tenant/{id}` | beta | Application | Application |  |  |
| PATCH | `/rp/onpremises/spoons/admin/tenant/{id}` | beta | Application | Application |  |  |
