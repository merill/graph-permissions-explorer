# CrossTenantIdentityMapping.Read.All

> Allows the app to read your tenant's all cross tenant identity mapping job details on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CrossTenantIdentityMapping.Read.All.html
Data checked: 2026-12-09

## Permission types

### Application

- Display name: Read all cross tenant identity mapping job details
- Description: Allows the app to read your tenant's cross tenant identity mapping job details as itself, without a signed-in user. Used by authorized services that integrate with cross tenant identity mapping.
- ID: cb05e9e0-87aa-465c-858a-0c85916c8499
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read all cross tenant identity mapping job details
- Description: Allows the app to read your tenant's all cross tenant identity mapping job details on behalf of the signed-in user.
- ID: 07bfcf5a-655d-440d-86ed-712989e08b7e
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (6)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/tenantRelationships/identityMappingJobs/{id}` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/tenantRelationships/identityMappingJobs/{id}/csvContent` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/tenantRelationships/identityMappingJobs/getJobsBySourceTenantId(sourceTenantId={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/tenantRelationships/identityMappingJobs/getReportBySourceTenantIdAndRequestId(sourceTenantId={id},requestId={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/tenantRelationships/identityMappingJobs/getReportedIdentitiesBySourceTenantIdAndRequestId(sourceTenantId={id},requestId={id})` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/tenantRelationships/identityMappingJobs/getReportsBySourceTenantId(sourceTenantId={id})` | beta | Application, Delegated | Application, Delegated |  |  |
