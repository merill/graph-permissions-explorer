# DynamicPermissionAssignments.Read.All

> Allows the app to read all governed Dynamic Access assignments and their lifecycle state in your organization for administrative inspection on behalf of the signed-in user. Access is tenant-wide, not limited to the signed-in user or an on-behalf-of target. Does not authorize changes or linked request content, and is not an inventory of all native grants.

Source: https://graphpermissions.merill.net/permission/DynamicPermissionAssignments.Read.All.html
Last changed: 2026-12-16 (2 APIs added)
Data checked: 2026-12-23

## Permission types

### Application

- Display name: Read all Dynamic Access assignments in the tenant
- Description: Allows the app to read all governed Dynamic Access assignments and their lifecycle state in your organization for administrative inspection without a signed-in user. Does not authorize changes or linked request content, and is not an inventory of all native grants.
- ID: 009809bc-2167-41d8-8c9d-17c0823c363f
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Dynamic Access assignments in the tenant
- Description: Allows the app to read all governed Dynamic Access assignments and their lifecycle state in your organization for administrative inspection on behalf of the signed-in user. Access is tenant-wide, not limited to the signed-in user or an on-behalf-of target. Does not authorize changes or linked request content, and is not an inventory of all native grants.
- ID: 985b2019-24a2-4f97-9911-727834ff32e2
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identitygovernance/dynamicpermissionsmanagement/assignments` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/assignments/{id}` | beta | Application, Delegated | Application | DynamicPermissionSubjectAccess.ReadWrite (Delegated) |  |
