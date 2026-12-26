# DynamicPermissionSessions.Read.All

> Allows the app to read all Dynamic Access sessions in your organization for administrative inspection on behalf of the signed-in user. Includes intent and clarification content. Access is tenant-wide, not limited to the signed-in user or an on-behalf-of target. Does not allow session creation, continuation, submission, or other changes.

Source: https://graphpermissions.merill.net/permission/DynamicPermissionSessions.Read.All.html
Last changed: 2026-12-16 (2 APIs added)
Data checked: 2026-12-26

## Permission types

### Application

- Display name: Read all Dynamic Access sessions in the tenant
- Description: Allows the app to read all Dynamic Access sessions in your organization for administrative inspection without a signed-in user. Includes intent and clarification content. Does not allow session creation, continuation, submission, or other changes.
- ID: 174b773e-ed63-4e09-b048-b5699d78b84b
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all Dynamic Access sessions in the tenant
- Description: Allows the app to read all Dynamic Access sessions in your organization for administrative inspection on behalf of the signed-in user. Includes intent and clarification content. Access is tenant-wide, not limited to the signed-in user or an on-behalf-of target. Does not allow session creation, continuation, submission, or other changes.
- ID: efef163b-c894-49d6-82ee-071472782863
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (2)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identitygovernance/dynamicpermissionsmanagement/sessions` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/sessions/{id}` | beta | Application, Delegated | Application | DynamicPermissionSubjectAccess.ReadWrite (Delegated) |  |
