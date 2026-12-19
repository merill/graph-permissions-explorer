# DynamicPermissionSubjectAccess.ReadWrite

> Allows the app to create and manage Dynamic Access sessions, submit access requests, and read related requests and assignments for the signed-in user, including requests they are authorized to make on behalf of another target. Allows approval or denial only when the signed-in user is an authorized approver. Does not allow tenant-wide administrative reads or access to arbitrary targets.

Source: https://graphpermissions.merill.net/permission/DynamicPermissionSubjectAccess.ReadWrite.html
Last changed: 2026-12-16 (12 APIs added)
Data checked: 2026-12-19

## Permission types


### Delegated

- Display name: Manage your Dynamic Access journeys
- Description: Allows the app to create and manage Dynamic Access sessions, submit access requests, and read related requests and assignments for the signed-in user, including requests they are authorized to make on behalf of another target. Allows approval or denial only when the signed-in user is an authorized approver. Does not allow tenant-wide administrative reads or access to arbitrary targets.
- ID: 68f8f0ef-0f3b-43ab-b937-b9dbafd6e98d
- Admin consent required: No
- Microsoft privilege level: 3 (High)

## APIs (12)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/identitygovernance/dynamicpermissionsmanagement/assignments/{id}` | beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/assignments/{id}/request` | beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/assignments/filterbycurrentidentity(on={id})` | beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/requests/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/dynamicpermissionsmanagement/requests/{id}/approve` | beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/dynamicpermissionsmanagement/requests/{id}/deny` | beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/requests/filterbycurrentidentity(on={id})` | beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/dynamicpermissionsmanagement/sessions` | beta | Delegated | Delegated |  |  |
| GET | `/identitygovernance/dynamicpermissionsmanagement/sessions/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/identitygovernance/dynamicpermissionsmanagement/sessions/{id}` | beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/dynamicpermissionsmanagement/sessions/{id}/clarify` | beta | Delegated | Delegated |  |  |
| POST | `/identitygovernance/dynamicpermissionsmanagement/sessions/{id}/submit` | beta | Delegated | Delegated |  |  |
