# TeamsTelephoneNumber.ReadWrite.All

> Allows the app to read and modify your tenant's acquired telephone number details on behalf of the signed-in admin user. Acquired telephone numbers may include attributes related to assigned object, emergency location, network site, etc.

Source: https://graphpermissions.merill.net/permission/TeamsTelephoneNumber.ReadWrite.All.html
Data checked: 2026-12-07

## Permission types

### Application

- Display name: Read and Modify Tenant-Acquired Telephone Number Details
- Description: Allows the app to read your tenant's acquired telephone number details, without a signed-in user. Acquired telephone numbers may include attributes related to assigned object, emergency location, network site, etc.
- ID: 0a42382f-155c-4eb1-9bdc-21548ccaa387
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and Modify Tenant-Acquired Telephone Number Details
- Description: Allows the app to read and modify your tenant's acquired telephone number details on behalf of the signed-in admin user. Acquired telephone numbers may include attributes related to assigned object, emergency location, network site, etc.
- ID: 424b07a8-1209-4d17-9fe4-9018a93a1024
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/teams/telephoneNumberManagement/numberAssignments` | v1.0, beta | Application, Delegated |  | TeamsTelephoneNumber.Read.All (Application) |  |
| GET | `/admin/teams/telephoneNumberManagement/numberAssignments/{id}` | v1.0, beta | Application, Delegated |  | TeamsTelephoneNumber.Read.All (Application) |  |
| POST | `/admin/teams/telephoneNumberManagement/numberAssignments/assignNumber` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/teams/telephoneNumberManagement/numberAssignments/unassignNumber` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/admin/teams/telephoneNumberManagement/numberAssignments/updateNumber` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/teams/telephoneNumberManagement/operations/{id}` | v1.0, beta | Application, Delegated |  | TeamsTelephoneNumber.Read.All (Application) |  |

## Data it exposes

- [numberAssignment](https://learn.microsoft.com/graph/api/resources/teamsadministration-numberassignment?view=graph-rest-1.0)
- [telephoneNumberLongRunningOperation](https://learn.microsoft.com/graph/api/resources/teamsadministration-telephonenumberlongrunningoperation?view=graph-rest-1.0)
