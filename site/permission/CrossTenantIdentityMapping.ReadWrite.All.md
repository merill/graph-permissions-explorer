# CrossTenantIdentityMapping.ReadWrite.All

> Allows the app to read and write your tenant's all cross tenant identity mapping job details on behalf of the signed-in user.

Source: https://graphpermissions.merill.net/permission/CrossTenantIdentityMapping.ReadWrite.All.html
Data checked: 2026-12-11

## Permission types

### Application

- Display name: Read and write all cross tenant identity mapping job details
- Description: Allows the app to read and write your tenant's cross tenant identity mapping job details as itself, without a signed-in user. Used by authorized services that integrate with cross tenant identity mapping.
- ID: 2a3968e7-2e35-4996-92e6-8a44a0e7d56c
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

### Delegated

- Display name: Read and write all cross tenant identity mapping job details
- Description: Allows the app to read and write your tenant's all cross tenant identity mapping job details on behalf of the signed-in user.
- ID: 1bc3f48a-9ebf-4bc3-beec-ec63bf290087
- Admin consent required: Yes
- Microsoft privilege level: 3 (High)

## APIs (16)

Least = this permission is the least privileged one for the API. Smaller = a lower privileged permission that also works.

| Method | Path | Versions | Works as | Least | Smaller permission | PowerShell |
|---|---|---|---|---|---|---|
| GET | `/tenantRelationships/identityMappingJobs/{id}` | beta | Application, Delegated |  | CrossTenantIdentityMapping.Read.All (Application) |  |
| GET | `/tenantRelationships/identityMappingJobs/{id}/csvContent` | beta | Application, Delegated |  | CrossTenantIdentityMapping.Read.All (Application) |  |
| POST | `/tenantRelationships/identityMappingJobs/autoMap` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/tenantRelationships/identityMappingJobs/copy` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/tenantRelationships/identityMappingJobs/copyAndAutoMap` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/tenantRelationships/identityMappingJobs/copyAndExport` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/tenantRelationships/identityMappingJobs/deleteIdentity` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/tenantRelationships/identityMappingJobs/exportCopiedIdentities` | beta | Application, Delegated | Application, Delegated |  |  |
| GET | `/tenantRelationships/identityMappingJobs/getJobsBySourceTenantId(sourceTenantId={id})` | beta | Application, Delegated |  | CrossTenantIdentityMapping.Read.All (Application) |  |
| GET | `/tenantRelationships/identityMappingJobs/getReportBySourceTenantIdAndRequestId(sourceTenantId={id},requestId={id})` | beta | Application, Delegated |  | CrossTenantIdentityMapping.Read.All (Application) |  |
| GET | `/tenantRelationships/identityMappingJobs/getReportedIdentitiesBySourceTenantIdAndRequestId(sourceTenantId={id},requestId={id})` | beta | Application, Delegated |  | CrossTenantIdentityMapping.Read.All (Application) |  |
| GET | `/tenantRelationships/identityMappingJobs/getReportsBySourceTenantId(sourceTenantId={id})` | beta | Application, Delegated |  | CrossTenantIdentityMapping.Read.All (Application) |  |
| POST | `/tenantRelationships/identityMappingJobs/mapIdentities` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/tenantRelationships/identityMappingJobs/removeAllData` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/tenantRelationships/identityMappingJobs/uploadCsv` | beta | Application, Delegated | Application, Delegated |  |  |
| POST | `/tenantRelationships/identityMappingJobs/uploadCsvAndMap` | beta | Application, Delegated | Application, Delegated |  |  |
