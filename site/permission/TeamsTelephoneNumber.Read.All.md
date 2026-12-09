# TeamsTelephoneNumber.Read.All

> Allows the app to read your tenant's acquired telephone number details on behalf of the signed-in admin user. Acquired telephone numbers may include attributes related to assigned object, emergency location, network site, etc.

Source: https://graphpermissions.merill.net/permission/TeamsTelephoneNumber.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read Tenant-Acquired Telephone Number Details
- Description: Allows the app to read your tenant's acquired telephone number details, without a signed-in user. Acquired telephone numbers may include attributes related to assigned object, emergency location, network site, etc.
- ID: 39b17d18-680c-41f4-b9c2-5f30629e7cb6
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read Tenant-Acquired Telephone Number Details
- Description: Allows the app to read your tenant's acquired telephone number details on behalf of the signed-in admin user. Acquired telephone numbers may include attributes related to assigned object, emergency location, network site, etc.
- ID: 1bc6eab1-058d-4557-b011-d4c41cec88b7
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (3)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/admin/teams/telephoneNumberManagement/numberAssignments` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/teams/telephoneNumberManagement/numberAssignments/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/admin/teams/telephoneNumberManagement/operations/{id}` | v1.0, beta | Application, Delegated | Application, Delegated |  |  |

## Data it exposes

- [numberAssignment](https://learn.microsoft.com/graph/api/resources/teamsadministration-numberassignment?view=graph-rest-1.0)
- [telephoneNumberLongRunningOperation](https://learn.microsoft.com/graph/api/resources/teamsadministration-telephonenumberlongrunningoperation?view=graph-rest-1.0)
