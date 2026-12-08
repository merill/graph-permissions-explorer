# OrgContact.Read

> 

Source: https://graphpermissions.merill.net/permission/OrgContact.Read.html
Data checked: 2026-12-08

## Permission types

### Application

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: Yes
- Microsoft privilege level: unknown

### Delegated

- Display name: 
- Description: 
- ID: n/a
- Admin consent required: No
- Microsoft privilege level: unknown

## APIs (1)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/contacts/{id}/transitiveReports/$count` | beta | Application, Delegated | Application, Delegated |  | Get-MgBetaContactTransitiveReportCount |
