# Policy.ReadWrite.MobilityManagement

> Allows the app to read and write your organization's mobility management policies on behalf of the signed-in user.  For example, a mobility management policy can set the enrollment scope for a given mobility management application.

Source: https://graphpermissions.merill.net/permission/Policy.ReadWrite.MobilityManagement.html
Data checked: 2026-12-07

## Permission types


### Delegated

- Display name: Read and write your organization's mobility management policies
- Description: Allows the app to read and write your organization's mobility management policies on behalf of the signed-in user.  For example, a mobility management policy can set the enrollment scope for a given mobility management application.
- ID: a8ead177-1889-4546-9387-f25e658e2a79
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (18)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/policies/mobileAppManagementPolicies` | beta | Delegated |  | Policy.Read.All (Delegated) | Get-MgBetaPolicyMobileAppManagementPolicy |
| GET | `/policies/mobileAppManagementPolicies/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileAppManagementPolicy |
| PATCH | `/policies/mobileAppManagementPolicies/{id}` | beta | Delegated | Delegated |  | Update-MgBetaPolicyMobileAppManagementPolicy |
| DELETE | `/policies/mobileAppManagementPolicies/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaPolicyMobileAppManagementPolicy |
| POST | `/policies/mobileappmanagementpolicies/{id}/includedgroups` | beta | Delegated | Delegated |  |  |
| GET | `/policies/mobileAppManagementPolicies/{id}/includedGroups` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileAppManagementPolicyIncludedGroup |
| DELETE | `/policies/mobileappmanagementpolicies/{id}/includedgroups/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/policies/mobileAppManagementPolicies/{id}/includedGroups/{id}/$ref` | beta | Delegated | Delegated |  |  |
| POST | `/policies/mobileAppManagementPolicies/{id}/includedGroups/$ref` | beta | Delegated | Delegated |  | New-MgBetaPolicyMobileAppManagementPolicyIncludedGroupByRef |
| GET | `/policies/mobileDeviceManagementPolicies` | beta | Delegated |  | Policy.Read.All (Delegated) | Get-MgBetaPolicyMobileDeviceManagementPolicy |
| GET | `/policies/mobileDeviceManagementPolicies/{id}` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileDeviceManagementPolicy |
| PATCH | `/policies/mobileDeviceManagementPolicies/{id}` | beta | Delegated | Delegated |  | Update-MgBetaPolicyMobileDeviceManagementPolicy |
| DELETE | `/policies/mobileDeviceManagementPolicies/{id}` | beta | Delegated | Delegated |  | Remove-MgBetaPolicyMobileDeviceManagementPolicy |
| POST | `/policies/mobiledevicemanagementpolicies/{id}/includedgroups` | beta | Delegated | Delegated |  |  |
| GET | `/policies/mobileDeviceManagementPolicies/{id}/includedGroups` | beta | Delegated | Delegated |  | Get-MgBetaPolicyMobileDeviceManagementPolicyIncludedGroup |
| DELETE | `/policies/mobiledevicemanagementpolicies/{id}/includedgroups/{id}` | beta | Delegated | Delegated |  |  |
| DELETE | `/policies/mobileDeviceManagementPolicies/{id}/includedGroups/{id}/$ref` | beta | Delegated | Delegated |  |  |
| POST | `/policies/mobileDeviceManagementPolicies/{id}/includedGroups/$ref` | beta | Delegated | Delegated |  | New-MgBetaPolicyMobileDeviceManagementPolicyIncludedGroupByRef |

## Data it exposes

- [group](https://learn.microsoft.com/graph/api/resources/group?view=graph-rest-1.0)
- [mobilityManagementPolicy](https://learn.microsoft.com/graph/api/resources/mobilitymanagementpolicy?view=graph-rest-1.0)
