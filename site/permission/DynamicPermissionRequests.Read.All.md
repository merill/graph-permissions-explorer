# DynamicPermissionRequests.Read.All

> Allows the app to read all Dynamic Access requests in your organization for administrative inspection on behalf of the signed-in user. Includes assessment and approval history. Access is tenant-wide, not limited to the signed-in user or an on-behalf-of target. Does not allow approval decisions, other changes, or access to session conversations.

Source: https://graphpermissions.merill.net/permission/DynamicPermissionRequests.Read.All.html
Last changed: 2026-12-16 (3 APIs added)
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read all Dynamic Access requests in the tenant
- Description: Allows the app to read all Dynamic Access requests in your organization for administrative inspection without a signed-in user. Includes assessment and approval history. Does not allow approval decisions, other changes, or access to session conversations.
- ID: f6553d0b-5d3e-4772-a288-45682f5c59d4
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Dynamic Access requests in the tenant
- Description: Allows the app to read all Dynamic Access requests in your organization for administrative inspection on behalf of the signed-in user. Includes assessment and approval history. Access is tenant-wide, not limited to the signed-in user or an on-behalf-of target. Does not allow approval decisions, other changes, or access to session conversations.
- ID: 61df72fa-8e06-441a-9a3d-338fa101451b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identitygovernance/dynamicpermissionsmanagement/assignments/{id}/request` | beta | Application, Delegated | Application | DynamicPermissionSubjectAccess.ReadWrite (Delegated) |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/requests` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/requests/{id}` | beta | Application, Delegated | Application | DynamicPermissionSubjectAccess.ReadWrite (Delegated) |  |
